---
layout: page
title: Anycast Testbed
---

TANGLED was conceived in 2016, during a BGP hackathon organized by CAIDA/UCSD. The first release of the TANGLED was presented during <a href="https://ripe73.ripe.net/archives/video/1429/">RIPE73 </a> meeting.
In the following years, we expanded the testbed, deploying anycast sites around the world.

The anycast research testbed has been created within the context of <a
href="https://www.utwente.nl/en/eemcs/dacs/">DACS</a>, a consortium
consisting of the University of Twente, SIDN Labs, NLnet Labs and
SURFnet.

<link rel="stylesheet" href="//fonts.googleapis.com/css?family=Lora:400,700,400italic,700italic" />
<link rel="stylesheet" href="//fonts.googleapis.com/css?family=Open+Sans:300italic,400italic,600italic,700italic,800italic,400,300,600,700,800" />

Address prefixes and ASN resources have been allocated by SURFnet and
RIPE NCC.

IPv4: 145.100.118.0/23<br>
IPv4: 145.116.218.0/23<br>
IPv6: 2001:610:9000::/40  <br>
<a href="https://apps.db.ripe.net/db-web-ui/#/lookup?source=RIPE&type=route&key=145.100.118.0%2F23AS1149">ASN 1149</a>
<hr>

The testbed currently in expansion and already has several locations
either operational or being installed.

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<div id="testbed-map" style="width:100%;height:480px;margin-bottom:1em;"></div>

<style>
.badge-vultr    { background-color:#007bff;color:white;padding:2px 8px;border-radius:4px;font-size:.85em; }
.badge-melbicom { background-color:#e67e22;color:white;padding:2px 8px;border-radius:4px;font-size:.85em; }
.badge-cybera   { background-color:#28a745;color:white;padding:2px 8px;border-radius:4px;font-size:.85em; }
.vp-table { border-collapse:collapse;width:100%;font-size:.92em; }
.vp-table th { border-bottom:2px solid #ddd;padding:6px 10px;cursor:pointer;user-select:none;white-space:nowrap; }
.vp-table th:hover { background:#f5f5f5; }
.vp-table td { padding:4px 10px;border-bottom:1px solid #f0f0f0; }
.vp-table tbody tr:hover td { background:#f5f5f5;cursor:pointer; }
.vp-table tbody tr.vp-selected td { background:#fff3cd; }
.vp-shape { display:block;overflow:visible; }
.vp-shape .s { stroke-width:1.2;fill-opacity:.9; }
.vp-shape.vultr .s    { fill:#007bff;stroke:#0056b3; }
.vp-shape.melbicom .s { fill:#e67e22;stroke:#b35700; }
.vp-shape.cybera .s   { fill:#28a745;stroke:#1e7e34; }
.vp-shape.hl          { transform:scale(1.35); }
.vp-shape.hl .s       { fill:#ffc107;stroke:#856404;stroke-width:2;fill-opacity:1; }
.vp-shape.inverse .s  { fill:#fff;stroke:none;fill-opacity:1; }
span > .vp-shape { display:inline-block;vertical-align:-1px;margin-right:5px; }
.vp-legend { background:white;padding:6px 8px;border-radius:4px;border:1px solid #ccc;font-size:13px;line-height:1.4; }
.vp-legend-item { display:flex;align-items:center;gap:7px;padding:3px 4px;border-radius:3px;cursor:pointer;user-select:none; }
.vp-legend-item:hover { background:#f0f0f0; }
.vp-legend-item .vp-shape { flex:none; }
.vp-legend-item .n { color:#888;margin-left:auto;padding-left:8px; }
.vp-legend-hint { color:#888;font-size:11px;padding:2px 4px 0; }
.vp-off { opacity:.35;text-decoration:line-through; }
.vp-key-item { cursor:pointer;user-select:none; }
#testbed-map:fullscreen,
#testbed-map.vp-map-max { width:100% !important;height:100% !important;margin:0 !important; }
#testbed-map.vp-map-max { position:fixed !important;top:0;left:0;z-index:10000; }
.vp-fs-btn { display:block;width:30px;height:30px;line-height:30px;text-align:center;font-size:18px;background:white;color:#333;cursor:pointer;text-decoration:none; }
.vp-fs-btn:hover { background:#f4f4f4; }
.vp-summary { margin:.8em 0 1em;font-size:.92em;line-height:1.6; }
.vp-summary b { white-space:nowrap; }
.sort-arrow { font-size:.75em;margin-left:3px;opacity:.5; }
</style>

<p style="margin-top:.5em;">
  <span id="vp-key"></span>
  &nbsp;—&nbsp; Click a provider to show or hide it. Click a column header to sort. Click a row to highlight it on the map.
</p>

<div id="vp-summary" class="vp-summary"></div>

<table class="vp-table" id="vp-table">
<thead><tr>
  <th onclick="vpSort(0)">Location<span class="sort-arrow" id="vp-arr-0"></span></th>
  <th onclick="vpSort(1)">City<span class="sort-arrow" id="vp-arr-1"></span></th>
  <th onclick="vpSort(2)">Country<span class="sort-arrow" id="vp-arr-2"></span></th>
  <th onclick="vpSort(3)">Continent<span class="sort-arrow" id="vp-arr-3"></span></th>
  <th onclick="vpSort(6)">Provider<span class="sort-arrow" id="vp-arr-6"></span></th>
</tr></thead>
<tbody id="vp-tbody"></tbody>
</table>

<p style="margin-top:1.2em;">
  The <a href="https://manycast.net">LACeS census</a> (manycast.net) is performed using Vultr only.
</p>

<br>
<hr>

<div class="col-sm-10 col-sm-offset-0">
    <div class="row text-center" style="align:left;text-align: left;margin-top: 10px;">
        Some other institutions are supporting our deployments:
        <ul>
         <li><a href="https://www.ripe.net/" target="_blank">RIPE NCC</a></li>
         <li><a href="http://www.fiu.edu/" target="_blank">Florida International University</a></li>
         <li><a href="http://www.isi.edu/home" target="_blank">USC/Information Sciences Institute</a></li>
         <li><a href="https://www.dk-hostmaster.dk/english" target="_blank">DK Hostmaster</a></li>
         <li><a href="https://www.sidnlabs.nl" target="_blank">SIDN Labs</a></li>
         <li><a href="https://www.cybera.ca/" target="_blank">Cybera</a></li>
     </ul>
     <br>
     We are also thankful to Nat Morris and John Heidemann for their support.
 </div>
</div>

<div class="container-fluid" style="margin: 0% 25% 0% 25%">
<div class="col-sm-12 col-sm-offset-0">
    <div class="row text-center"><br>
            <a href="http://www.utwente.nl/"><img src="/img/twente.png"></a>
            <a href="http://www.sidn.nl/"><img src="/img/sidn-logo.png"></a>
            <a href="https://nlnetlabs.nl/"><img src="/img/nlnetlab.png"></a>
            <a href="https://surfnet.nl/"><img src="/img/surfnet.png"></a>
            <a href="https://nwo.nl/"><img src="/img/nwo.jpg"></a>
    </div>
</div>
</div>

<script>
// [location, city, country, continent, lat, lon, provider]
var vpSites = [
  ["br-sao", "São Paulo",    "Brazil",        "South America", -23.5471, -46.6372, "Vultr"],
  ["us-hnl", "Honolulu",     "USA",           "North America",  21.3078,-157.8592, "Vultr"],
  ["nl-ams", "Amsterdam",    "Netherlands",   "Europe",         52.3785,   4.8998, "Vultr"],
  ["us-atl", "Atlanta",      "USA",           "North America",  33.7884, -84.4433, "Vultr"],
  ["in-blr", "Bangalore",    "India",         "Asia",           12.9762,  77.6033, "Vultr"],
  ["us-ord", "Chicago",      "USA",           "North America",  42.0067, -88.0048, "Vultr"],
  ["us-dfw", "Dallas",       "USA",           "North America",  32.7870, -96.7983, "Vultr"],
  ["in-del", "Delhi",        "India",         "Asia",           28.5799,  77.3299, "Vultr"],
  ["de-fra", "Frankfurt",    "Germany",       "Europe",         50.1109,   8.6820, "Vultr"],
  ["za-jnb", "Johannesburg", "South Africa",  "Africa",        -26.2023,  28.0436, "Vultr"],
  ["gb-lhr", "London",       "United Kingdom","Europe",         51.5085,  -0.1257, "Vultr"],
  ["us-lax", "Los Angeles",  "USA",           "North America",  34.0607,-118.2397, "Vultr"],
  ["es-mad", "Madrid",       "Spain",         "Europe",         40.4168,  -3.6847, "Vultr"],
  ["gb-man", "Manchester",   "United Kingdom","Europe",         55.7167,  -2.2667, "Vultr"],
  ["au-mel", "Melbourne",    "Australia",     "Oceania",       -37.8396, 144.9423, "Vultr"],
  ["mx-mex", "Mexico City",  "Mexico",        "North America",  19.4285, -99.1276, "Vultr"],
  ["us-mia", "Miami",        "USA",           "North America",  25.8118, -80.2364, "Vultr"],
  ["in-bom", "Mumbai",       "India",         "Asia",           19.0760,  72.8774, "Vultr"],
  ["us-ewr", "Newark",       "USA",           "North America",  40.5545, -74.4602, "Vultr"],
  ["jp-itm", "Osaka",        "Japan",         "Asia",           34.6942, 135.5022, "Vultr"],
  ["fr-cdg", "Paris",        "France",        "Europe",         48.9165,   2.3843, "Vultr"],
  ["cl-scl", "Santiago",     "Chile",         "South America", -33.4265, -70.5665, "Vultr"],
  ["us-sea", "Seattle",      "USA",           "North America",  47.3809,-122.2348, "Vultr"],
  ["kr-icn", "Seoul",        "South Korea",   "Asia",           37.5663, 126.9772, "Vultr"],
  ["us-sjc", "San Jose",     "USA",           "North America",  37.3541,-121.9555, "Vultr"],
  ["sg-sgp", "Singapore",    "Singapore",     "Asia",            1.2900, 103.8503, "Vultr"],
  ["se-sto", "Stockholm",    "Sweden",        "Europe",         59.3812,  17.9003, "Vultr"],
  ["au-syd", "Sydney",       "Australia",     "Oceania",       -33.9022, 151.2003, "Vultr"],
  ["il-tlv", "Tel Aviv",     "Israel",        "Asia",           32.1142,  34.9739, "Vultr"],
  ["jp-nrt", "Tokyo",        "Japan",         "Asia",           35.6895, 139.6923, "Vultr"],
  ["ca-yto", "Toronto",      "Canada",        "North America",  43.6537, -79.3829, "Vultr"],
  ["pl-waw", "Warsaw",       "Poland",        "Europe",         52.2298,  21.0118, "Vultr"],
  ["us-atl", "Atlanta",      "USA",           "North America",  33.7884, -84.4433, "Melbicom"],
  ["es-mad", "Madrid",       "Spain",         "Europe",         40.4168,  -3.6847, "Melbicom"],
  ["se-sto", "Stockholm",    "Sweden",        "Europe",         59.3812,  17.9003, "Melbicom"],
  ["in-mum", "Mumbai",       "India",         "Asia",           19.0760,  72.8774, "Melbicom"],
  ["sn-sin", "Singapore",    "Singapore",     "Asia",            1.2900, 103.8503, "Melbicom"],
  ["us-lax", "Los Angeles",  "USA",           "North America",  34.0607,-118.2397, "Melbicom"],
  ["ua-fuj", "Fujairah",     "UAE",           "Asia",           25.1164,  56.3414, "Melbicom"],
  ["ni-lag", "Lagos",        "Nigeria",       "Africa",          6.4530,   3.3958, "Melbicom"],
  ["fr-par", "Paris",        "France",        "Europe",         48.9165,   2.3843, "Melbicom"],
  ["bu-sof", "Sofia",        "Bulgaria",      "Europe",         42.6975,  23.3242, "Melbicom"],
  ["it-pal", "Palermo",      "Italy",         "Europe",         38.1158,  13.3597, "Melbicom"],
  ["li-vil", "Vilnius",      "Lithuania",     "Europe",         54.6892,  25.2800, "Melbicom"],
  ["la-rig", "Riga",         "Latvia",        "Europe",         56.9460,  24.1059, "Melbicom"],
  ["de-fra", "Frankfurt",    "Germany",       "Europe",         50.1109,   8.6820, "Melbicom"],
  ["fr-mrs", "Marseille",    "France",        "Europe",         43.2965,   5.3698, "Melbicom"],
  ["nl-ams", "Amsterdam",    "Netherlands",   "Europe",         52.3785,   4.8998, "Melbicom"],
  ["ca-yyc", "Calgary",      "Canada",        "North America",  51.0447,-114.0719, "Cybera"],
  ["ca-yeg", "Edmonton",     "Canada",        "North America",  53.5461,-113.4938, "Cybera"]
];

// --- Providers: colour AND shape, so they can be told apart without colour ---
var PROVIDERS = [
  {name: 'Vultr',    shape: 'circle'},
  {name: 'Melbicom', shape: 'square'},
  {name: 'Cybera',   shape: 'triangle'}
];
var vpShapeOf = {};
PROVIDERS.forEach(function(p) { vpShapeOf[p.name] = p.shape; });
var vpHidden = {};   // provider name -> true when filtered out

function vpShape(provider, size, extraClass) {
  var body = {
    circle:   '<circle class="s" cx="7" cy="7" r="6"/>',
    square:   '<rect class="s" x="1.5" y="1.5" width="11" height="11" rx="1"/>',
    triangle: '<polygon class="s" points="7,0.8 13.4,12.6 0.6,12.6"/>'
  }[vpShapeOf[provider]];
  return '<svg class="vp-shape ' + provider.toLowerCase() + (extraClass ? ' ' + extraClass : '') +
         '" width="' + size + '" height="' + size + '" viewBox="0 0 14 14" aria-hidden="true">' + body + '</svg>';
}
function vpBadge(provider) {
  return '<span class="badge-' + provider.toLowerCase() + '">' + vpShape(provider, 10, 'inverse') + provider + '</span>';
}
function vpVisible(s) { return !vpHidden[s[6]]; }
function coordKey(s) { return s[4].toFixed(4) + ',' + s[5].toFixed(4); }

// --- Map ---
var map = L.map('testbed-map').setView([20, 10], 2);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  maxZoom: 18
}).addTo(map);

// One marker per visible site. Sites in the same city are placed side by side
// (a fixed pixel offset), so every marker stays visible at any zoom.
var DOT = 14, GAP = 13;
var vpMarkers = [];          // index in vpSites -> marker (null when hidden)
var vpMarkerLayer = L.layerGroup().addTo(map);

function vpBuildMarkers() {
  vpMarkerLayer.clearLayers();
  var groups = {};
  vpSites.forEach(function(s) {
    if (!vpVisible(s)) return;
    var k = coordKey(s);
    (groups[k] = groups[k] || []).push(s);
  });
  vpMarkers = vpSites.map(function(s) {
    if (!vpVisible(s)) return null;
    var group = groups[coordKey(s)];
    var dx = (group.indexOf(s) - (group.length - 1) / 2) * GAP;
    var icon = L.divIcon({
      className: '',
      html: vpShape(s[6], DOT),
      iconSize: [DOT, DOT],
      iconAnchor: [DOT / 2 - dx, DOT / 2],
      popupAnchor: [dx, -DOT / 2]
    });
    var m = L.marker([s[4], s[5]], {icon: icon, title: s[1] + ' (' + s[6] + ')'});
    var lines = group.map(function(o) { return '<span>' + vpShape(o[6], 10) + '</span>' + o[0] + ' &mdash; ' + o[6]; });
    m.bindPopup('<b>' + s[1] + ', ' + s[2] + '</b><br>' + lines.join('<br>'));
    vpMarkerLayer.addLayer(m);
    return m;
  });
}

function vpSetHighlight(marker, on) {
  var el = marker.getElement();
  if (el) el.firstChild.classList.toggle('hl', on);
  marker.setZIndexOffset(on ? 1000 : 0);
}

// --- Legend (on the map) and key (above the table): click to show/hide a provider ---
function vpCount(name) { return vpSites.filter(function(s) { return s[6] === name; }).length; }

var vpLegendEl = null;
var legend = L.control({position:'bottomright'});
legend.onAdd = function() {
  vpLegendEl = L.DomUtil.create('div', 'vp-legend');
  L.DomEvent.disableClickPropagation(vpLegendEl);
  L.DomEvent.disableScrollPropagation(vpLegendEl);
  PROVIDERS.forEach(function(p) {
    var item = L.DomUtil.create('div', 'vp-legend-item', vpLegendEl);
    item.dataset.provider = p.name;
    item.setAttribute('role', 'button');
    item.setAttribute('tabindex', '0');
    item.title = 'Show/hide ' + p.name;
    item.innerHTML = vpShape(p.name, 13) + '<span>' + p.name + '</span><span class="n">' + vpCount(p.name) + '</span>';
    L.DomEvent.on(item, 'click', function() { vpToggleProvider(p.name); });
    L.DomEvent.on(item, 'keydown', function(e) {
      if (e.key === 'Enter' || e.key === ' ') { L.DomEvent.preventDefault(e); vpToggleProvider(p.name); }
    });
  });
  var hint = L.DomUtil.create('div', 'vp-legend-hint', vpLegendEl);
  hint.textContent = 'click to show/hide';
  return vpLegendEl;
};
legend.addTo(map);

(function() {
  var key = document.getElementById('vp-key');
  key.innerHTML = PROVIDERS.map(function(p) {
    return '<span class="vp-key-item" role="button" tabindex="0" title="Show/hide ' + p.name +
           '" data-provider="' + p.name + '">' + vpBadge(p.name) + '</span>';
  }).join('&nbsp; ');
  key.querySelectorAll('.vp-key-item').forEach(function(el) {
    el.addEventListener('click', function() { vpToggleProvider(el.dataset.provider); });
    el.addEventListener('keydown', function(e) {
      if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); vpToggleProvider(el.dataset.provider); }
    });
  });
})();

function vpToggleProvider(name) {
  vpHidden[name] = !vpHidden[name];
  document.querySelectorAll('[data-provider="' + name + '"]').forEach(function(el) {
    el.classList.toggle('vp-off', !!vpHidden[name]);
    el.setAttribute('aria-pressed', vpHidden[name] ? 'false' : 'true');
  });
  vpClearSelection();
  map.closePopup();
  vpBuildMarkers();
  vpRefreshTable();
  vpRenderSummary();
}

// Fullscreen button. Uses the browser Fullscreen API; where that is missing or
// refused (e.g. iPhone Safari, embedded browsers) the map fills the window instead.
var mapEl = document.getElementById('testbed-map');
function vpSetMaximized(on) {
  mapEl.classList.toggle('vp-map-max', on);
  map.invalidateSize();
}
(function() {
  var fsControl = L.control({position:'topleft'});
  fsControl.onAdd = function() {
    var wrap = L.DomUtil.create('div', 'leaflet-bar');
    var btn = L.DomUtil.create('a', 'vp-fs-btn', wrap);
    btn.href = '#';
    btn.title = 'Toggle fullscreen';
    btn.setAttribute('role', 'button');
    btn.innerHTML = '&#x26F6;';
    L.DomEvent.disableClickPropagation(wrap);
    L.DomEvent.on(btn, 'click', function(e) {
      L.DomEvent.preventDefault(e);
      var fsEl = document.fullscreenElement || document.webkitFullscreenElement;
      var req  = mapEl.requestFullscreen || mapEl.webkitRequestFullscreen;
      if (fsEl) { (document.exitFullscreen || document.webkitExitFullscreen).call(document); return; }
      if (mapEl.classList.contains('vp-map-max')) { vpSetMaximized(false); return; }
      if (!req) { vpSetMaximized(true); return; }
      var p = req.call(mapEl);
      if (p && p.catch) p.catch(function() { vpSetMaximized(true); });
      // Some embedded browsers neither grant nor refuse the request: fall back after a moment.
      setTimeout(function() {
        if (!(document.fullscreenElement || document.webkitFullscreenElement)) vpSetMaximized(true);
      }, 1500);
    });
    return wrap;
  };
  fsControl.addTo(map);
  ['fullscreenchange', 'webkitfullscreenchange'].forEach(function(ev) {
    document.addEventListener(ev, function() {
      if (document.fullscreenElement || document.webkitFullscreenElement) mapEl.classList.remove('vp-map-max');
      map.invalidateSize();
    });
  });
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape' && mapEl.classList.contains('vp-map-max')) vpSetMaximized(false);
  });
})();

// --- Table ---
var vpSortCol = -1, vpSortAsc = true;
var vpSelectedRow = null, vpSelectedMarker = null;

function vpRender(data) {
  var tbody = document.getElementById('vp-tbody');
  tbody.innerHTML = '';
  data.forEach(function(s) {
    var tr = document.createElement('tr');
    tr.dataset.idx = s._origIdx;
    tr.innerHTML =
      '<td>' + s[0] + '</td>' +
      '<td>' + s[1] + '</td>' +
      '<td>' + s[2] + '</td>' +
      '<td>' + s[3] + '</td>' +
      '<td>' + vpBadge(s[6]) + '</td>';
    tr.addEventListener('click', function() { vpRowClick(this); });
    tbody.appendChild(tr);
  });
}

function vpClearSelection() {
  if (vpSelectedRow) vpSelectedRow.classList.remove('vp-selected');
  if (vpSelectedMarker) vpSetHighlight(vpSelectedMarker, false);
  vpSelectedRow = vpSelectedMarker = null;
}

function vpRowClick(tr) {
  vpClearSelection();
  vpSelectedRow = tr;
  tr.classList.add('vp-selected');
  tr.scrollIntoView({block:'nearest', behavior:'smooth'});

  var marker = vpMarkers[parseInt(tr.dataset.idx)];
  if (!marker) return;
  vpSelectedMarker = marker;
  vpSetHighlight(marker, true);
  map.setView(marker.getLatLng(), Math.max(map.getZoom(), 4), {animate: true});
  marker.openPopup();
}

// Visible rows, in the current sort order
function vpRefreshTable() {
  var rows = [];
  vpSites.forEach(function(s, i) {
    if (!vpVisible(s)) return;
    var c = s.slice(); c._origIdx = i; rows.push(c);
  });
  if (vpSortCol >= 0) {
    var col = vpSortCol;
    rows.sort(function(a, b) {
      var va = a[col], vb = b[col];
      if (typeof va === 'number') return vpSortAsc ? va - vb : vb - va;
      return vpSortAsc ? String(va).localeCompare(String(vb)) : String(vb).localeCompare(String(va));
    });
  }
  vpRender(rows);
}

function vpSort(col) {
  if (vpSortCol === col) { vpSortAsc = !vpSortAsc; }
  else { vpSortCol = col; vpSortAsc = true; }

  document.querySelectorAll('#vp-table .sort-arrow').forEach(function(el) {
    el.textContent = el.id === 'vp-arr-' + col ? (vpSortAsc ? ' ▲' : ' ▼') : '';
  });
  vpClearSelection();
  vpRefreshTable();
}

// --- Summary of unique cities, countries and continents (visible providers only) ---
function vpRenderSummary() {
  var sites = vpSites.filter(vpVisible);
  function uniq(col) {
    var seen = {};
    sites.forEach(function(s) { seen[s[col]] = true; });
    return Object.keys(seen).sort(function(a, b) { return a.localeCompare(b); });
  }
  var rows = [['Cities', uniq(1)], ['Countries', uniq(2)], ['Continents', uniq(3)]];
  document.getElementById('vp-summary').innerHTML =
    '<b>' + sites.length + ' sites</b><br>' +
    rows.map(function(r) {
      return '<b>' + r[0] + ' (' + r[1].length + '):</b> ' + (r[1].join(', ') || '&mdash;');
    }).join('<br>');
}

// Initial render
vpBuildMarkers();
vpRefreshTable();
vpRenderSummary();
</script>
