<h2>1. Transport</h2>
<ul>
<li>Unix stream socket at <code>$XDG_RUNTIME_DIR/jff.&lt;WAYLAND_DISPLAY&gt;.sock</code> (falls back to the temp dir if <code>XDG_RUNTIME_DIR</code> is unset).</li>
<li>Permissions are <code>0600</code>.</li>
<li>The path is exported to every child jff starts as <code>$JFF_SOCKET</code>.</li>
<li>The CLI <code>jff msg &lt;args...&gt;</code> joins its args with spaces and sends them as one line. If <code>JFF_SOCKET</code> is unset it scans <code>$XDG_RUNTIME_DIR</code> for the first live <code>jff.*.sock</code>.</li>
<li>CLI exit code: 0 when the reply starts with <code>{"ok":true</code>, otherwise 1.</li>
<li><strong>Normal request:</strong> the client sends one line of text ending in <code>\n</code>, then half-closes its write side. jff replies with one line of JSON ending in <code>\n</code>, then closes the connection.</li>
<li><strong><code>watch</code>:</strong> the client sends one line and keeps its side open. jff streams one JSON object per line until the client closes (EOF) or is disconnected. Anything sent after the <code>watch</code> line is ignored.</li>
<li>Requests are limited to 4096 bytes.</li>
</ul>
<h2>2. Replies</h2>
<ul>
<li>Success: <code>{"ok":true, ...payload}</code></li>
<li>Failure: <code>{"ok":false,"error":"message"}</code></li>
<li>Clients must ignore unknown members and unknown events, because more may be added.</li>
</ul>
<h2>3. Common objects</h2>
<h3>View (a window)</h3>
<pre><code class="language-json">{"id":1,"app_id":"foot","title":"~","x":40,"y":40,"width":800,"height":600,
 "maximized":false,"fullscreen":false,"focused":true,"output":"DP-1","workspace":1}
</code></pre>
<ul>
<li><code>id</code> is a number assigned when the window appears. It is never reused while jff runs.</li>
<li><code>app_id</code>, <code>title</code> and <code>output</code> can be null.</li>
<li><code>workspace</code> counts from 1.</li>
<li><code>x</code> and <code>y</code> are in the shared space (below).</li>
</ul>
<h3>Shared space</h3>
<p>One global coordinate system across all monitors. Each output has an origin. In the author's setup HDMI-A-2 is at x=0, width 2560, and DP-1 is at x=2560, width 1920. All <code>x</code> and <code>y</code> in events, layers, popups, clicks and <code>move-cursor</code> use it.</p>
<h3>Output</h3>
<pre><code class="language-json">{"name":"DP-1","x":2560,"y":0,"width":1920,"height":1080,"scanout":false}
</code></pre>
<ul>
<li><code>scanout</code> is true while the primary plane shows a client buffer directly (direct scanout).</li>
</ul>
<h3>Layer (a layer-shell surface: bar, panel, launcher, wallpaper)</h3>
<pre><code class="language-json">{"id":4,"namespace":"Nbar-Top","layer":"top","output":"DP-1","x":2560,"y":0,"width":1920,"height":44}
</code></pre>
<ul>
<li><code>layer</code> is one of <code>background</code>, <code>bottom</code>, <code>top</code>, <code>overlay</code>.</li>
<li><code>namespace</code> is chosen by the client. It is not guaranteed unique, and <code>wallpaper</code> appears once per output.</li>
<li><code>id</code> is the layer's own number, separate from view and popup ids. It is never reused while jff runs.</li>
</ul>
<h3>Popup (a menu or popover)</h3>
<pre><code class="language-json">{"id":8,"view":null,"layer":5,"layer_namespace":"Nbar-Bottom","x":3463,"y":1005,"width":118,"height":28}
</code></pre>
<ul>
<li>It belongs to either a <code>view</code> (id) or a <code>layer</code> (id), and the other one is null.</li>
<li><code>layer_namespace</code> is the owning layer's namespace, or null for window popups.</li>
<li><code>x</code> and <code>y</code> are the popup's own top-left in the shared space.</li>
</ul>
<h2>4. Request/response commands</h2>

Command | Arguments | Success reply | Notes
-- | -- | -- | --
views | none | {"ok":true,"views":[VIEW,...]} | Takes no view id.
focused | none | {"ok":true,"view":VIEW} | Takes no view id. Reply when nothing has the keyboard not confirmed from source.
view-info [ID] | optional view id | {"ok":true,"view":VIEW} | Without an id: the focused view.
close [ID] | optional view id | {"ok":true} | Sends a close request to the client.
maximize [ID] | optional view id | {"ok":true,"view":VIEW} |  
unmaximize [ID] | optional view id | {"ok":true,"view":VIEW} |  
toggle-maximize [ID] | optional view id | {"ok":true,"view":VIEW} |  
fullscreen [ID] | optional view id | {"ok":true,"view":VIEW} |  
unfullscreen [ID] | optional view id | {"ok":true,"view":VIEW} |  
focus ID | required view id | {"ok":true,"view":VIEW} | Switches workspace if needed. With the overview open it picks the window and closes the overview.
workspaces | none | {"ok":true,"workspace":2,"count":9} | workspace is the shown one, from 1.
workspace N\|next\|prev | number from 1, next, or prev | same as workspaces | Errors if N is above the count.
move-to-workspace N [ID] | workspace from 1, optional view id | not confirmed from source | Without an id it moves the focused view.
move-cursor X Y | two whole numbers (negatives allowed) | {"ok":true,"x":3000,"y":500} | Absolute, in the shared space. See below.
status | none | {"ok":true,"views":[...],"workspace":2,"count":9} |  
screenshot-area | none | {"ok":true} | Reply comes once the selection has started.
screenshot-fullscreen | none | {"ok":true} | The monitor under the pointer.
screenshot-window | none | {"ok":true} | The focused window.
spawn-sh LINE | rest of the line, verbatim | not confirmed from source | Run through sh -c. The reply only says it started.
spawn PROG [ARG...] | whitespace-split, no quoting | not confirmed from source | No shell.
watch [GROUP...] | optional groups | streaming (section 5) | Handled by the accept loop, not the normal request path.


<h3>Ordering within one batch</h3>
<p>Monitors added or changed, views opened, changes on existing views, shown workspace, focus, views closed (after the <code>focus</code> that moved away), monitors removed, overview, screenshot selection, lock. Layers open before views and close after them. Popups open after their view or layer and close before it.</p>
<h3>Click events</h3>
<ul>
<li><code>button</code> is the Linux code: 272 left, 273 right, 274 middle.</li>
<li>Fired on every button press that reaches normal client handling. Not fired while the overview or the screenshot selection is open.</li>
<li>Queued clicks go out before the other events of the same batch.</li>
</ul>
<p>Target shapes:</p>
<pre><code class="language-json">{"event":"click","button":273,"x":3514,"y":1037,"target":"layer","id":5,"namespace":"Nbar-Bottom","layer":"background","output":"DP-1","popup":false}
{"event":"click","button":272,"x":3145,"y":364,"target":"view","id":1,"app_id":"kitty","title":"jff msg watch ~"}
{"event":"click","button":272,"x":1495,"y":232,"target":null}
</code></pre>
<ul>
<li>For a layer target, <code>popup</code> is true when the press landed on a menu belonging to that panel.</li>
<li>Wallpaper and other surfaces that take no pointer input appear as <code>target:null</code>.</li>
</ul>
<h3>Other watch behavior</h3>
<ul>
<li><code>geometry</code> is coalesced: at most one per view per event-loop iteration.</li>
<li><code>focus</code> is null while a layer surface such as a panel or launcher has the keyboard.</li>
<li>Events are only produced when something changed.</li>
<li>A watcher with 256 KiB of unsent events is disconnected, and can reconnect to get a fresh snapshot.</li>
<li>jff never blocks on a slow watcher.</li>
</ul>