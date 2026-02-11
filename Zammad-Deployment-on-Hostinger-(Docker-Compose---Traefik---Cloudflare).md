<html>
<body>
<!--StartFragment--><h1 data-start="106" data-end="178">Zammad Deployment on Hostinger (Docker Compose + Traefik + Cloudflare)</h1>
<h2 data-start="180" data-end="191">Overview</h2>
<p data-start="193" data-end="274">This guide documents the deployment of <strong data-start="232" data-end="248">Zammad 6.5.x</strong> on a Hostinger VPS using:</p>
<ul data-start="276" data-end="410">
<li data-start="276" data-end="292">
<p data-start="278" data-end="292">Docker Compose</p>
</li>
<li data-start="293" data-end="318">
<p data-start="295" data-end="318">Traefik (reverse proxy)</p>
</li>
<li data-start="319" data-end="343">
<p data-start="321" data-end="343">Cloudflare (DNS + SSL)</p>
</li>
<li data-start="344" data-end="359">
<p data-start="346" data-end="359">PostgreSQL 17</p>
</li>
<li data-start="360" data-end="369">
<p data-start="362" data-end="369">Redis 7</p>
</li>
<li data-start="370" data-end="381">
<p data-start="372" data-end="381">Memcached</p>
</li>
<li data-start="382" data-end="410">
<p data-start="384" data-end="410">Optional Elasticsearch 8.x</p>
</li>
</ul>
<p data-start="412" data-end="538">This configuration avoids Docker Compose features that break in Hostinger’s UI (anchors, <code data-start="501" data-end="506">${}</code> substitutions, version blocks).</p>
<hr data-start="540" data-end="543">
<h1 data-start="545" data-end="559">Architecture</h1>
<pre class="overflow-visible! px-0!" data-start="561" data-end="766"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Cloudflare (</span><span><span class="hljs-keyword">Full</span></span><span> </span><span><span class="hljs-keyword">Strict</span></span><span> SSL)
        ↓
Traefik (HTTPS termination)
        ↓
Zammad Nginx (port </span><span><span class="hljs-number">8080</span></span><span>)
        ↓
Rails </span><span><span class="hljs-keyword">Server</span></span><span> (</span><span><span class="hljs-number">3000</span></span><span> </span><span><span class="hljs-type">internal</span></span><span>)
        ↓
PostgreSQL / Redis / Memcached / Elasticsearch
</span></span></code></div></div></pre>
<hr data-start="768" data-end="771">
<h1 data-start="773" data-end="788">Prerequisites</h1>
<ul data-start="790" data-end="982">
<li data-start="790" data-end="844">
<p data-start="792" data-end="844">Hostinger VPS with Docker + Docker Compose installed</p>
</li>
<li data-start="845" data-end="888">
<p data-start="847" data-end="888">Traefik running and managing ports 80/443</p>
</li>
<li data-start="889" data-end="930">
<p data-start="891" data-end="930">DNS for:<br data-start="899" data-end="902">
<code data-start="904" data-end="930">support.calderacyber.com</code></p>
</li>
<li data-start="931" data-end="982">
<p data-start="933" data-end="982">Cloudflare SSL mode set to:<br data-start="960" data-end="963">
<strong data-start="965" data-end="982">Full (Strict)</strong></p>
</li>
</ul>
<hr data-start="984" data-end="987">
<h1 data-start="989" data-end="1038">Critical System Requirement (for Elasticsearch)</h1>
<p data-start="1040" data-end="1066">If enabling Elasticsearch:</p>
<pre class="overflow-visible! px-0!" data-start="1068" data-end="1113"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sysctl -w vm.max_map_count=262144
</span></span></code></div></div></pre>
<p data-start="1115" data-end="1126">To persist:</p>
<pre class="overflow-visible! px-0!" data-start="1128" data-end="1190"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">echo</span></span><span> </span><span><span class="hljs-string">"vm.max_map_count=262144"</span></span><span> &gt;&gt; /etc/sysctl.conf
</span></span></code></div></div></pre>
<hr data-start="1192" data-end="1195">
<h1 data-start="1197" data-end="1218">Directory Structure</h1>
<p data-start="1220" data-end="1248">Example deployment location:</p>
<pre class="overflow-visible! px-0!" data-start="1250" data-end="1288"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/opt/zammad/docker-compose.yml
</span></span></code></div></div></pre>
<hr data-start="1290" data-end="1293">
<h1 data-start="1295" data-end="1333">Docker Compose File (Hostinger-Safe)</h1>
<p data-start="1335" data-end="1348">This version:</p>
<ul data-start="1349" data-end="1478">
<li data-start="1349" data-end="1374">
<p data-start="1351" data-end="1374">Does NOT use <code data-start="1364" data-end="1374">version:</code></p>
</li>
<li data-start="1375" data-end="1402">
<p data-start="1377" data-end="1402">Does NOT use YAML anchors</p>
</li>
<li data-start="1403" data-end="1445">
<p data-start="1405" data-end="1445">Does NOT use <code data-start="1418" data-end="1423">${}</code> variable substitution</p>
</li>
<li data-start="1446" data-end="1478">
<p data-start="1448" data-end="1478">Uses explicit restart policies</p>
</li>
</ul>
<p data-start="1480" data-end="1578">(Use the working compose file from your environment — the one that successfully brought nginx up.)</p>
<hr data-start="1580" data-end="1583">
<h1 data-start="1585" data-end="1622">Key Environment Variables Explained</h1>
<p data-start="1624" data-end="1665">These MUST be consistent across services:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Variable | Purpose
-- | --
ZAMMAD_FQDN | Public domain
ZAMMAD_HTTP_TYPE | Must be https behind Traefik
RAILS_TRUSTED_PROXIES | Required for reverse proxy setups
POSTGRESQL_* | DB connectivity
REDIS_URL | Websocket/session backend
ELASTICSEARCH_ENABLED | true/false toggle

</div></div>
<p data-start="1999" data-end="2007">Example:</p>
<pre class="overflow-visible! px-0!" data-start="2009" data-end="2156"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">ZAMMAD_FQDN</span></span><span>=support.calderacyber.com
</span><span><span class="hljs-attr">ZAMMAD_HTTP_TYPE</span></span><span>=https
</span><span><span class="hljs-attr">RAILS_TRUSTED_PROXIES</span></span><span>=</span><span><span class="hljs-number">10.0</span></span><span>.</span><span><span class="hljs-number">0.0</span></span><span>/</span><span><span class="hljs-number">8</span></span><span>,</span><span><span class="hljs-number">172.16</span></span><span>.</span><span><span class="hljs-number">0.0</span></span><span>/</span><span><span class="hljs-number">12</span></span><span>,</span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">0.0</span></span><span>/</span><span><span class="hljs-number">16</span></span><span>
</span><span><span class="hljs-attr">TZ</span></span><span>=America/Denver
</span></span></code></div></div></pre>
<hr data-start="2158" data-end="2161">
<h1 data-start="2163" data-end="2183">Initial Deployment</h1>
<p data-start="2185" data-end="2212">From the compose directory:</p>
<pre class="overflow-visible! px-0!" data-start="2214" data-end="2246"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker compose up -d
</span></span></code></div></div></pre>
<p data-start="2248" data-end="2261">Monitor logs:</p>
<pre class="overflow-visible! px-0!" data-start="2263" data-end="2334"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker logs -f zammond-docker-compose-convene-zammad-init-1
</span></span></code></div></div></pre>
<p data-start="2336" data-end="2347">Wait until:</p>
<ul data-start="2349" data-end="2520">
<li data-start="2349" data-end="2379">
<p data-start="2351" data-end="2379">Database migrations complete</p>
</li>
<li data-start="2380" data-end="2402">
<p data-start="2382" data-end="2402">Settings are written</p>
</li>
<li data-start="2403" data-end="2424">
<p data-start="2405" data-end="2424">Rails server starts</p>
</li>
<li data-start="2425" data-end="2520">
<p data-start="2427" data-end="2448">Nginx stops printing:</p>
<pre class="overflow-visible! px-0!" data-start="2451" data-end="2520"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>waiting for init </span><span><span class="hljs-attribute">container</span></span><span> </span><span><span class="hljs-selector-tag">to</span></span><span> finish install or update...
</span></span></code></div></div></pre>
</li>
</ul>
<hr data-start="2522" data-end="2525">
<h1 data-start="2527" data-end="2570">Resetting the Environment (Clean Rebuild)</h1>
<p data-start="2572" data-end="2594">If something is stuck:</p>
<pre class="overflow-visible! px-0!" data-start="2596" data-end="2675"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker compose down --volumes --remove-orphans
docker compose up -d
</span></span></code></div></div></pre>
<p data-start="2677" data-end="2705">To reset only Elasticsearch:</p>
<pre class="overflow-visible! px-0!" data-start="2707" data-end="2763"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker volume </span><span><span class="hljs-built_in">rm</span></span><span> &lt;elasticsearch-volume-name&gt;
</span></span></code></div></div></pre>
<hr data-start="2765" data-end="2768">
<h1 data-start="2770" data-end="2799">Traefik Configuration Notes</h1>
<p data-start="2801" data-end="2825">Ensure Traefik forwards:</p>
<ul data-start="2827" data-end="2902">
<li data-start="2827" data-end="2855">
<p data-start="2829" data-end="2855"><code data-start="2829" data-end="2855">X-Forwarded-Proto: https</code></p>
</li>
<li data-start="2856" data-end="2902">
<p data-start="2858" data-end="2902"><code data-start="2858" data-end="2902">X-Forwarded-Host: support.calderacyber.com</code></p>
</li>
</ul>
<p data-start="2904" data-end="2933">If missing, Zammad will show:</p>
<ul data-start="2934" data-end="2981">
<li data-start="2934" data-end="2947">
<p data-start="2936" data-end="2947">CSRF errors</p>
</li>
<li data-start="2948" data-end="2964">
<p data-start="2950" data-end="2964">Redirect loops</p>
</li>
<li data-start="2965" data-end="2981">
<p data-start="2967" data-end="2981">Login failures</p>
</li>
</ul>
<hr data-start="2983" data-end="2986">
<h1 data-start="2988" data-end="3014">Cloudflare Configuration</h1>
<p data-start="3016" data-end="3025">SSL Mode:</p>
<ul data-start="3026" data-end="3047">
<li data-start="3026" data-end="3047">
<p data-start="3028" data-end="3047">✅ <strong data-start="3030" data-end="3047">Full (Strict)</strong></p>
</li>
</ul>
<p data-start="3049" data-end="3069">Do NOT use Flexible.</p>
<hr data-start="3071" data-end="3074">
<h1 data-start="3076" data-end="3094">Verifying Health</h1>
<p data-start="3096" data-end="3113">Check containers:</p>
<pre class="overflow-visible! px-0!" data-start="3115" data-end="3136"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker ps
</span></span></code></div></div></pre>
<p data-start="3138" data-end="3151">Check Zammad:</p>
<pre class="overflow-visible! px-0!" data-start="3153" data-end="3194"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>curl -I http://127.0.0.1:8080
</span></span></code></div></div></pre>
<p data-start="3196" data-end="3205">Expected:</p>
<pre class="overflow-visible! px-0!" data-start="3206" data-end="3232"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>HTTP/</span><span><span class="hljs-number">1.1</span></span><span> </span><span><span class="hljs-number">302</span></span><span> </span><span><span class="hljs-built_in">Found</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3234" data-end="3237">
<h1 data-start="3239" data-end="3260">Elasticsearch Notes</h1>
<p data-start="3262" data-end="3273">If enabled:</p>
<ul data-start="3275" data-end="3459">
<li data-start="3275" data-end="3315">
<p data-start="3277" data-end="3315">Version must match the data directory.</p>
</li>
<li data-start="3316" data-end="3368">
<p data-start="3318" data-end="3368">You cannot downgrade ES versions once data exists.</p>
</li>
<li data-start="3369" data-end="3459">
<p data-start="3371" data-end="3382">If you see:</p>
<pre class="overflow-visible! px-0!" data-start="3385" data-end="3424"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">data</span></span><span> path </span><span><span class="hljs-keyword">is</span></span><span> not compatible
</span></span></code></div></div></pre>
<p data-start="3427" data-end="3459">Delete the Elasticsearch volume.</p>
</li>
</ul>
<hr data-start="3461" data-end="3464">
<h1 data-start="3466" data-end="3493">Common Problems and Fixes</h1>
<h2 data-start="3495" data-end="3529">1. Nginx Stuck Waiting for Init</h2>
<p data-start="3531" data-end="3537">Cause:</p>
<ul data-start="3538" data-end="3609">
<li data-start="3538" data-end="3551">
<p data-start="3540" data-end="3551">Init failed</p>
</li>
<li data-start="3552" data-end="3568">
<p data-start="3554" data-end="3568">DB unreachable</p>
</li>
<li data-start="3569" data-end="3609">
<p data-start="3571" data-end="3609">Elasticsearch unreachable (if enabled)</p>
</li>
</ul>
<p data-start="3611" data-end="3615">Fix:</p>
<pre class="overflow-visible! px-0!" data-start="3616" data-end="3653"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker logs zammad-init-1
</span></span></code></div></div></pre>
<hr data-start="3655" data-end="3658">
<h2 data-start="3660" data-end="3696">2. CSRF Token Verification Failed</h2>
<p data-start="3698" data-end="3704">Cause:</p>
<ul data-start="3705" data-end="3763">
<li data-start="3705" data-end="3728">
<p data-start="3707" data-end="3728">Proxy headers missing</p>
</li>
<li data-start="3729" data-end="3750">
<p data-start="3731" data-end="3750">Incorrect HTTP type</p>
</li>
<li data-start="3751" data-end="3763">
<p data-start="3753" data-end="3763">Wrong FQDN</p>
</li>
</ul>
<p data-start="3765" data-end="3772">Verify:</p>
<pre class="overflow-visible! px-0!" data-start="3773" data-end="3830"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">ZAMMAD_HTTP_TYPE</span></span><span>=https
</span><span><span class="hljs-attr">ZAMMAD_FQDN</span></span><span>=correct-domain
</span></span></code></div></div></pre>
<hr data-start="3832" data-end="3835">
<h2 data-start="3837" data-end="3867">3. Elasticsearch Crash Loop</h2>
<p data-start="3869" data-end="3875">Cause:</p>
<ul data-start="3876" data-end="3926">
<li data-start="3876" data-end="3904">
<p data-start="3878" data-end="3904"><code data-start="3878" data-end="3896">vm.max_map_count</code> not set</p>
</li>
<li data-start="3905" data-end="3926">
<p data-start="3907" data-end="3926">ES version mismatch</p>
</li>
</ul>
<p data-start="3928" data-end="3932">Fix:</p>
<ul data-start="3933" data-end="3964">
<li data-start="3933" data-end="3945">
<p data-start="3935" data-end="3945">Set sysctl</p>
</li>
<li data-start="3946" data-end="3964">
<p data-start="3948" data-end="3964">Delete ES volume</p>
</li>
</ul>
<hr data-start="3966" data-end="3969">
<h1 data-start="3971" data-end="3988">Backup Strategy</h1>
<p data-start="3990" data-end="4024">Zammad backup container stores to:</p>
<pre class="overflow-visible! px-0!" data-start="4026" data-end="4049"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/var/tmp/zammad
</span></span></code></div></div></pre>
<p data-start="4051" data-end="4061">Mapped to:</p>
<pre class="overflow-visible! px-0!" data-start="4062" data-end="4090"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>zammad-backup volume
</span></span></code></div></div></pre>
<p data-start="4092" data-end="4120">You can extract backups via:</p>
<pre class="overflow-visible! px-0!" data-start="4122" data-end="4180"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker </span><span><span class="hljs-built_in">cp</span></span><span> &lt;backup-container&gt;:/var/tmp/zammad .
</span></span></code></div></div></pre>
<hr data-start="4182" data-end="4185">
<h1 data-start="4187" data-end="4215">Production Recommendations</h1>
<ul data-start="4217" data-end="4384">
<li data-start="4217" data-end="4253">
<p data-start="4219" data-end="4253">Change default PostgreSQL password</p>
</li>
<li data-start="4254" data-end="4284">
<p data-start="4256" data-end="4284">Enable daily offsite backups</p>
</li>
<li data-start="4285" data-end="4305">
<p data-start="4287" data-end="4305">Monitor disk usage</p>
</li>
<li data-start="4306" data-end="4384">
<p data-start="4308" data-end="4317">Consider:</p>
<ul data-start="4320" data-end="4384">
<li data-start="4320" data-end="4349">
<p data-start="4322" data-end="4349">External managed PostgreSQL</p>
</li>
<li data-start="4352" data-end="4384">
<p data-start="4354" data-end="4384">External managed Elasticsearch</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4386" data-end="4389">
<h1 data-start="4391" data-end="4408">Upgrade Process</h1>
<ol data-start="4410" data-end="4611">
<li data-start="4410" data-end="4445">
<p data-start="4413" data-end="4445">Update image tag in compose file</p>
</li>
<li data-start="4446" data-end="4505">
<p data-start="4449" data-end="4464">Pull new image:</p>
<pre class="overflow-visible! px-0!" data-start="4468" data-end="4505"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker compose pull
</span></span></code></div></div></pre>
</li>
<li data-start="4506" data-end="4559">
<p data-start="4509" data-end="4517">Restart:</p>
<pre class="overflow-visible! px-0!" data-start="4521" data-end="4559"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker compose up -d
</span></span></code></div></div></pre>
</li>
<li data-start="4560" data-end="4611">
<p data-start="4563" data-end="4611">Init container will run migrations automatically</p>
</li>
</ol>
<hr data-start="4613" data-end="4616">
<h1 data-start="4618" data-end="4646">Final Validation Checklist</h1>
<ul class="contains-task-list" data-start="4648" data-end="4876">
<li class="task-list-item" data-start="4648" data-end="4682">
<p data-start="4654" data-end="4682"><input disabled="" type="checkbox"> Cloudflare SSL Full (Strict)</p>
</li>
<li class="task-list-item" data-start="4683" data-end="4715">
<p data-start="4689" data-end="4715"><input disabled="" type="checkbox"> Traefik forwarding headers</p>
</li>
<li class="task-list-item" data-start="4716" data-end="4741">
<p data-start="4722" data-end="4741"><input disabled="" type="checkbox"> ZAMMAD_FQDN correct</p>
</li>
<li class="task-list-item" data-start="4742" data-end="4770">
<p data-start="4748" data-end="4770"><input disabled="" type="checkbox"> ZAMMAD_HTTP_TYPE=https</p>
</li>
<li class="task-list-item" data-start="4771" data-end="4807">
<p data-start="4777" data-end="4807"><input disabled="" type="checkbox"> Rails logs show correct domain</p>
</li>
<li class="task-list-item" data-start="4808" data-end="4835">
<p data-start="4814" data-end="4835"><input disabled="" type="checkbox"> No nginx waiting loop</p>
</li>
<li class="task-list-item" data-start="4836" data-end="4876">
<p data-start="4842" data-end="4876"><input disabled="" type="checkbox"> Elasticsearch healthy (if enabled)</p></li></ul><!--EndFragment-->
</body>
</html>