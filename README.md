<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Music Bingo Card Generator (2-Up Portrait - Spotify Import)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @media print {
      @page {
        size: portrait;
        margin: 0.2in;
      }
      body {
        background: #ffffff !important;
        margin: 0 !important;
        padding: 0 !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
      .no-print {
        display: none !important;
      }
      .print-only-container {
        display: block !important;
        width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
      }
      .print-sheet {
        width: 100%;
        height: 10.55in;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        page-break-after: always;
        break-inside: avoid;
        box-sizing: border-box;
      }
      .print-sheet:last-child {
        page-break-after: auto;
      }
      .bingo-card-print {
        height: 5.06in;
        width: 100%;
        border: 2.5px solid #1e293b;
        border-radius: 8px;
        padding: 6px 10px;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        box-sizing: border-box;
        background: #ffffff;
      }
      .bingo-grid-print {
        display: grid;
        grid-template-columns: repeat(5, 1fr);
        grid-template-rows: 26px repeat(5, minmax(0, 1fr));
        gap: 2.5px;
        flex: 1;
        margin-top: 4px;
      }
      .cut-line-wrapper {
        width: 100%;
        height: 0.28in;
        display: flex;
        align-items: center;
        justify-content: center;
        position: relative;
      }
      .cut-line-dash {
        width: 100%;
        border-top: 2px dashed #64748b;
      }
      .cut-line-badge {
        position: absolute;
        background: #ffffff;
        padding: 0 12px;
        font-size: 11px;
        font-weight: 800;
        letter-spacing: 0.14em;
        color: #334155;
        text-transform: uppercase;
      }
    }

    @media screen {
      .print-only-container {
        display: none;
      }
    }

    .sheet-preview-box {
      aspect-ratio: 8.5 / 11;
      max-width: 740px;
      margin: 0 auto 2rem auto;
      background: #ffffff;
      border: 1px solid #cbd5e1;
      box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
      padding: 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border-radius: 6px;
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen font-sans">

  <!-- Interactive App UI (Hidden when printing) -->
  <div class="no-print max-w-6xl mx-auto px-4 py-6">
    <header class="bg-gradient-to-r from-indigo-700 via-purple-700 to-fuchsia-700 text-white rounded-2xl p-6 shadow-lg mb-6">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        <div>
          <h1 class="text-2xl md:text-3xl font-extrabold tracking-tight">Music Bingo Card Generator</h1>
          <p class="text-indigo-100 text-sm md:text-base mt-1">
            Import tracks from Spotify or paste a playlist &mdash; generates extra-large-print 5&times;5 cards formatted 2 per portrait page with a center cut line.
          </p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="loadSampleSongs()" class="bg-white/15 hover:bg-white/25 text-white text-sm font-semibold px-3.5 py-2 rounded-lg transition cursor-pointer">
            Load Sample (50)
          </button>
          <button type="button" onclick="generateCards()" class="bg-emerald-400 hover:bg-emerald-300 text-slate-950 text-sm font-bold px-4 py-2 rounded-lg shadow transition cursor-pointer">
            Generate Bingo Cards
          </button>
        </div>
      </div>
    </header>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      <!-- Left Controls Panel -->
      <div class="lg:col-span-5 space-y-5">

        <!-- Section 1: Spotify Import -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-3">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="inline-block w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
              <h2 class="font-bold text-slate-800 text-base">1. Import from Spotify</h2>
            </div>
            <span id="spotifyStatusBadge" class="text-[11px] font-semibold bg-slate-100 text-slate-600 px-2.5 py-0.5 rounded-full">Not connected</span>
          </div>

          <p class="text-xs text-slate-500">
            Paste a public Spotify playlist link to try instant no-login import, or connect your Spotify account (PKCE OAuth) for private playlists and full API reliability.
          </p>

          <div>
            <label for="spotifyUrlInput" class="block text-xs font-semibold text-slate-700 mb-1">Spotify Playlist URL or URI</label>
            <div class="flex gap-2">
              <input type="text" id="spotifyUrlInput"
                placeholder="https://open.spotify.com/playlist/..."
                class="flex-1 rounded-lg border border-slate-300 px-3 py-2 text-xs font-mono focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 outline-none" />
              <button type="button" id="btnFetchPlaylist" onclick="handleImportSpotifyPlaylist()"
                class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3.5 py-2 rounded-lg shadow-sm transition cursor-pointer whitespace-nowrap">
                Load Tracks
              </button>
            </div>
          </div>

          <div id="spotifyMessageBox" class="hidden rounded-lg p-2.5 text-xs"></div>

          <!-- Collapsible Spotify Account Connection (PKCE) -->
          <details id="spotifyAuthDetails" class="border border-slate-200 rounded-xl bg-slate-50 p-3">
            <summary class="text-xs font-bold text-slate-700 cursor-pointer select-none flex items-center justify-between">
              <span>Connect Spotify Account (for private playlists / 2026 API)</span>
            </summary>
            <div class="mt-3 space-y-2.5 text-xs text-slate-600">
              <p class="leading-relaxed">
                Uses secure browser-only <strong>PKCE OAuth</strong> (no client secret needed). Create a free app in the
                <a href="https://developer.spotify.com/dashboard" target="_blank" rel="noopener" class="text-indigo-600 underline font-semibold">Spotify Developer Dashboard</a>
                and add this exact Redirect URI:
              </p>
              <div class="flex items-center gap-1.5">
                <input type="text" id="redirectUriDisplay" readonly
                  class="flex-1 bg-white border border-slate-300 rounded px-2 py-1 font-mono text-[11px] text-slate-700" />
                <button type="button" onclick="copyRedirectUri()" class="bg-white hover:bg-slate-100 border border-slate-300 rounded px-2 py-1 text-[11px] font-semibold cursor-pointer">
                  Copy
                </button>
              </div>
              <p id="fileProtocolWarning" class="hidden text-[11px] text-amber-800 bg-amber-50 border border-amber-200 rounded p-2">
                <strong>Note:</strong> Spotify OAuth requires an <code>http://localhost</code> or <code>https://</code> URL (opening via <code>file://</code> cannot receive OAuth callbacks). Run a local server (e.g., <code>python -m http.server 8000</code>) or host the file to use account login.
              </p>
              <div>
                <label for="spotifyClientIdInput" class="block font-semibold text-slate-700 mb-1">Spotify Client ID</label>
                <input type="text" id="spotifyClientIdInput" placeholder="Paste your 32-character Spotify Client ID"
                  onchange="saveSpotifyClientId()"
                  class="w-full bg-white rounded-lg border border-slate-300 px-2.5 py-1.5 font-mono text-xs focus:ring-2 focus:ring-emerald-500 outline-none" />
              </div>
              <div class="flex flex-wrap items-center gap-2 pt-1">
                <button type="button" id="btnSpotifyConnect" onclick="startSpotifyPKCELogin()"
                  class="bg-slate-900 hover:bg-slate-800 text-white font-bold px-3 py-1.5 rounded-lg text-xs transition cursor-pointer">
                  Connect Spotify Account
                </button>
                <button type="button" id="btnSpotifyDisconnect" onclick="disconnectSpotify()"
                  class="hidden bg-white hover:bg-rose-50 text-rose-700 border border-rose-300 font-semibold px-3 py-1.5 rounded-lg text-xs transition cursor-pointer">
                  Disconnect
                </button>
              </div>

              <!-- User Playlists Picker (shown once connected) -->
              <div id="userPlaylistsSection" class="hidden pt-2 border-t border-slate-200 space-y-1.5">
                <label for="userPlaylistSelect" class="block font-semibold text-slate-700">Or pick one of your Spotify playlists:</label>
                <div class="flex gap-2">
                  <select id="userPlaylistSelect" class="flex-1 bg-white rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs outline-none">
                    <option value="">-- Select a playlist --</option>
                  </select>
                  <button type="button" onclick="loadSelectedUserPlaylist()"
                    class="bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-3 py-1.5 rounded-lg text-xs cursor-pointer">
                    Import
                  </button>
                </div>
              </div>
            </div>
          </details>
        </div>

        <!-- Section 2: Song Titles List -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5">
          <div class="flex items-center justify-between mb-2">
            <label for="songInput" class="font-bold text-slate-800 text-base">2. Song Titles List</label>
            <span id="songCountBadge" class="text-xs font-semibold bg-indigo-100 text-indigo-800 px-2.5 py-1 rounded-full">0 songs</span>
          </div>
          <p class="text-xs text-slate-500 mb-3">
            Loaded from Spotify or pasted manually (one per line). Track numbers, timestamps, and duplicates are cleaned automatically.
          </p>
          <textarea id="songInput" rows="9" oninput="updateSongStats()"
            class="w-full rounded-xl border border-slate-300 p-3 text-sm font-mono focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none"
            placeholder="Paste song titles here..."></textarea>

          <div class="mt-3 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
            <label class="inline-flex items-center gap-2 cursor-pointer select-none">
              <input type="checkbox" id="stripArtistCheckbox" checked onchange="updateSongStats()" class="rounded text-indigo-600 focus:ring-indigo-500" />
              <span>Strip &ldquo; - Artist&rdquo; suffix (maximizes title font size)</span>
            </label>
            <button type="button" onclick="clearSongs()" class="text-rose-600 hover:underline font-medium cursor-pointer">Clear list</button>
          </div>
        </div>

        <!-- Section 3: Card & Print Settings -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 space-y-4">
          <h2 class="font-bold text-slate-800 text-base">3. Card &amp; Print Settings</h2>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="cardTitleInput" class="block text-xs font-semibold text-slate-600 mb-1">Card Header Title</label>
              <input type="text" id="cardTitleInput" value="MUSIC BINGO"
                class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
            </div>
            <div>
              <label for="cardSubtitleInput" class="block text-xs font-semibold text-slate-600 mb-1">Subtitle / Theme</label>
              <input type="text" id="cardSubtitleInput" value="60s, 70s &amp; 80s Classics"
                class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
            </div>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="cardCountInput" class="block text-xs font-semibold text-slate-600 mb-1">Number of Cards</label>
              <input type="number" id="cardCountInput" value="100" min="1" max="500"
                class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
            </div>
            <div>
              <label for="freeTextInput" class="block text-xs font-semibold text-slate-600 mb-1">Center Free Square</label>
              <input type="text" id="freeTextInput" value="FREE"
                class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
            </div>
          </div>

          <div class="pt-1 flex flex-col sm:flex-row gap-2.5">
            <button type="button" onclick="generateCards()" class="flex-1 bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2.5 px-4 rounded-xl shadow transition cursor-pointer">
              Generate Cards
            </button>
            <button type="button" onclick="window.print()" class="flex-1 bg-slate-900 hover:bg-slate-800 text-white font-bold py-2.5 px-4 rounded-xl shadow transition cursor-pointer">
              Print / Save PDF
            </button>
          </div>

          <div class="flex flex-col sm:flex-row gap-2.5">
            <button type="button" onclick="exportStandaloneHTML()" class="flex-1 bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold py-2 px-3 rounded-xl border border-slate-300 text-xs transition cursor-pointer">
              Export Standalone Print HTML
            </button>
            <button type="button" onclick="exportCallSheetCSV()" class="flex-1 bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold py-2 px-3 rounded-xl border border-slate-300 text-xs transition cursor-pointer">
              Export Host Call Sheet (CSV)
            </button>
          </div>
        </div>
      </div>

      <!-- Right Preview Panel -->
      <div class="lg:col-span-7">
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5">
          <div class="flex flex-wrap items-center justify-between gap-3 pb-4 mb-4 border-b border-slate-200">
            <div>
              <h2 class="font-bold text-slate-800 text-base">Live Preview (2-Up Portrait XL Titles)</h2>
              <p id="deckSummaryText" class="text-xs text-slate-500">Showing generated cards</p>
            </div>

            <div class="flex items-center gap-2">
              <div class="inline-flex rounded-lg bg-slate-100 p-1 border border-slate-200 text-xs font-semibold">
                <button type="button" id="btnModeSheet" onclick="setPreviewMode('sheet')" class="px-3 py-1.5 rounded-md bg-white shadow-sm text-indigo-700 cursor-pointer">
                  2-Up Print Sheet
                </button>
                <button type="button" id="btnModeSingle" onclick="setPreviewMode('single')" class="px-3 py-1.5 rounded-md text-slate-600 hover:text-slate-900 cursor-pointer">
                  Single Card
                </button>
              </div>
            </div>
          </div>

          <!-- Pagination Controls -->
          <div class="flex items-center justify-between mb-4 bg-slate-50 px-3 py-2 rounded-xl border border-slate-200">
            <button type="button" onclick="prevPage()" class="px-3 py-1.5 bg-white border border-slate-300 rounded-lg text-xs font-semibold hover:bg-slate-100 cursor-pointer">
              &larr; Previous
            </button>
            <span id="pageIndicator" class="text-xs font-bold text-slate-700">Page 1 of 50</span>
            <button type="button" onclick="nextPage()" class="px-3 py-1.5 bg-white border border-slate-300 rounded-lg text-xs font-semibold hover:bg-slate-100 cursor-pointer">
              Next &rarr;
            </button>
          </div>

          <div id="previewStage" class="overflow-x-auto"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Dedicated Print Container (All Pages, 2 Cards Per Portrait Sheet) -->
  <div id="printContainer" class="print-only-container"></div>

  <script>
    const SAMPLE_SONGS = [
      "Sweet Caroline - Neil Diamond",
      "Don't Stop Believin' - Journey",
      "Dancing Queen - ABBA",
      "Bohemian Rhapsody - Queen",
      "I Wanna Dance with Somebody - Whitney Houston",
      "Billie Jean - Michael Jackson",
      "Hotel California - Eagles",
      "Take On Me - a-ha",
      "Livin' on a Prayer - Bon Jovi",
      "Stayin' Alive - Bee Gees",
      "Superstition - Stevie Wonder",
      "Brown Eyed Girl - Van Morrison",
      "September - Earth, Wind & Fire",
      "Africa - Toto",
      "Piano Man - Billy Joel",
      "Hey Jude - The Beatles",
      "Respect - Aretha Franklin",
      "Girls Just Want to Have Fun - Cyndi Lauper",
      "Sweet Home Alabama - Lynyrd Skynyrd",
      "I Will Survive - Gloria Gaynor",
      "Jessie's Girl - Rick Springfield",
      "Footloose - Kenny Loggins",
      "Summer of '69 - Bryan Adams",
      "American Pie - Don McLean",
      "Take Me Home, Country Roads - John Denver",
      "Every Breath You Take - The Police",
      "Like a Prayer - Madonna",
      "Purple Rain - Prince",
      "My Girl - The Temptations",
      "Build Me Up Buttercup - The Foundations",
      "Y.M.C.A. - Village People",
      "Beat It - Michael Jackson",
      "Another One Bites the Dust - Queen",
      "Eye of the Tiger - Survivor",
      "Wake Me Up Before You Go-Go - Wham!",
      "Come On Eileen - Dexys Midnight Runners",
      "Tainted Love - Soft Cell",
      "Sweet Dreams (Are Made of This) - Eurythmics",
      "Careless Whisper - George Michael",
      "Don't You (Forget About Me) - Simple Minds",
      "Walk Like an Egyptian - The Bangles",
      "Total Eclipse of the Heart - Bonnie Tyler",
      "Margaritaville - Jimmy Buffett",
      "Rocket Man - Elton John",
      "Tiny Dancer - Elton John",
      "Go Your Own Way - Fleetwood Mac",
      "Dreams - Fleetwood Mac",
      "Lean on Me - Bill Withers",
      "Ain't No Mountain High Enough - Marvin Gaye",
      "Good Vibrations - The Beach Boys"
    ];

    let generatedCards = [];
    let currentSongs = [];
    let previewMode = 'sheet';
    let currentPage = 0;

    // =========================================================
    // SPOTIFY INTEGRATION (URL EXTRACTOR + PKCE OAUTH + 2026 API)
    // =========================================================
    const SPOTIFY_STORAGE_KEYS = {
      clientId: 'mb_spotify_client_id',
      accessToken: 'mb_spotify_access_token',
      tokenExpiresAt: 'mb_spotify_token_expires_at',
      codeVerifier: 'mb_spotify_code_verifier',
      oauthState: 'mb_spotify_oauth_state'
    };

    function getRedirectUri() {
      return window.location.origin + window.location.pathname;
    }

    function showSpotifyMessage(text, type = 'info') {
      const box = document.getElementById('spotifyMessageBox');
      box.classList.remove('hidden', 'bg-emerald-50', 'text-emerald-800', 'border-emerald-200',
        'bg-rose-50', 'text-rose-800', 'border-rose-200',
        'bg-amber-50', 'text-amber-800', 'border-amber-200',
        'bg-indigo-50', 'text-indigo-800', 'border-indigo-200');
      box.classList.add('border');
      if (type === 'success') {
        box.classList.add('bg-emerald-50', 'text-emerald-800', 'border-emerald-200');
      } else if (type === 'error') {
        box.classList.add('bg-rose-50', 'text-rose-800', 'border-rose-200');
      } else if (type === 'warn') {
        box.classList.add('bg-amber-50', 'text-amber-800', 'border-amber-200');
      } else {
        box.classList.add('bg-indigo-50', 'text-indigo-800', 'border-indigo-200');
      }
      box.innerHTML = text;
    }

    function extractPlaylistId(input) {
      if (!input) return null;
      const trimmed = input.trim();
      // Match spotify:playlist:ID
      const uriMatch = trimmed.match(/spotify:playlist:([a-zA-Z0-9]+)/);
      if (uriMatch) return uriMatch[1];
      // Match open.spotify.com/playlist/ID or intl-xx/playlist/ID
      const urlMatch = trimmed.match(/open\.spotify\.com\/(?:intl-[a-z]+\/)?playlist\/([a-zA-Z0-9]+)/);
      if (urlMatch) return urlMatch[1];
      // Match raw 22-char base62 playlist ID
      if (/^[a-zA-Z0-9]{15,30}$/.test(trimmed)) return trimmed;
      return null;
    }

    function saveSpotifyClientId() {
      const val = document.getElementById('spotifyClientIdInput').value.trim();
      if (val) {
        localStorage.setItem(SPOTIFY_STORAGE_KEYS.clientId, val);
      } else {
        localStorage.removeItem(SPOTIFY_STORAGE_KEYS.clientId);
      }
    }

    function copyRedirectUri() {
      const input = document.getElementById('redirectUriDisplay');
      input.select();
      navigator.clipboard?.writeText(input.value);
      showSpotifyMessage('Redirect URI copied to clipboard.', 'info');
    }

    function getValidSpotifyToken() {
      const token = localStorage.getItem(SPOTIFY_STORAGE_KEYS.accessToken);
      const expiresAt = parseInt(localStorage.getItem(SPOTIFY_STORAGE_KEYS.tokenExpiresAt) || '0', 10);
      if (token && Date.now() < expiresAt - 30000) {
        return token;
      }
      return null;
    }

    function updateSpotifyConnectionUI(profileName = null) {
      const badge = document.getElementById('spotifyStatusBadge');
      const btnConnect = document.getElementById('btnSpotifyConnect');
      const btnDisconnect = document.getElementById('btnSpotifyDisconnect');
      const userPlaylistsSec = document.getElementById('userPlaylistsSection');
      const token = getValidSpotifyToken();

      if (token) {
        badge.textContent = profileName ? `Connected: ${profileName}` : 'Account Connected';
        badge.className = 'text-[11px] font-semibold bg-emerald-100 text-emerald-800 px-2.5 py-0.5 rounded-full';
        btnConnect.textContent = 'Reconnect Account';
        btnDisconnect.classList.remove('hidden');
        userPlaylistsSec.classList.remove('hidden');
      } else {
        badge.textContent = 'Not connected';
        badge.className = 'text-[11px] font-semibold bg-slate-100 text-slate-600 px-2.5 py-0.5 rounded-full';
        btnConnect.textContent = 'Connect Spotify Account';
        btnDisconnect.classList.add('hidden');
        userPlaylistsSec.classList.add('hidden');
      }
    }

    function disconnectSpotify() {
      localStorage.removeItem(SPOTIFY_STORAGE_KEYS.accessToken);
      localStorage.removeItem(SPOTIFY_STORAGE_KEYS.tokenExpiresAt);
      updateSpotifyConnectionUI();
      showSpotifyMessage('Disconnected Spotify account.', 'info');
    }

    function generateRandomString(length) {
      const possible = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-._~';
      const values = crypto.getRandomValues(new Uint8Array(length));
      return Array.from(values, x => possible[x % possible.length]).join('');
    }

    async function sha256Base64Url(plain) {
      const encoder = new TextEncoder();
      const data = encoder.encode(plain);
      const hash = await crypto.subtle.digest('SHA-256', data);
      return btoa(String.fromCharCode(...new Uint8Array(hash)))
        .replace(/\+/g, '-')
        .replace(/\//g, '_')
        .replace(/=+$/, '');
    }

    async function startSpotifyPKCELogin() {
      if (window.location.protocol === 'file:') {
        showSpotifyMessage('Spotify login requires running over <code>http://localhost</code> or <code>https://</code> rather than a local <code>file://</code> path.', 'warn');
        return;
      }
      const clientId = document.getElementById('spotifyClientIdInput').value.trim();
      if (!clientId) {
        showSpotifyMessage('Enter your Spotify Client ID first (from developer.spotify.com/dashboard).', 'error');
        return;
      }
      saveSpotifyClientId();

      const verifier = generateRandomString(64);
      const challenge = await sha256Base64Url(verifier);
      const state = generateRandomString(16);

      localStorage.setItem(SPOTIFY_STORAGE_KEYS.codeVerifier, verifier);
      localStorage.setItem(SPOTIFY_STORAGE_KEYS.oauthState, state);

      const params = new URLSearchParams({
        client_id: clientId,
        response_type: 'code',
        redirect_uri: getRedirectUri(),
        code_challenge_method: 'S256',
        code_challenge: challenge,
        state: state,
        scope: 'playlist-read-private playlist-read-collaborative'
      });

      window.location.href = `https://accounts.spotify.com/authorize?${params.toString()}`;
    }

    async function handleSpotifyOAuthCallback() {
      const urlParams = new URLSearchParams(window.location.search);
      const code = urlParams.get('code');
      const state = urlParams.get('state');
      const error = urlParams.get('error');

      if (!code && !error) return;

      // Clean query params from URL
      window.history.replaceState({}, document.title, getRedirectUri());

      if (error) {
        showSpotifyMessage(`Spotify authorization canceled or failed: ${escapeHTML(error)}`, 'error');
        return;
      }

      const savedState = localStorage.getItem(SPOTIFY_STORAGE_KEYS.oauthState);
      const verifier = localStorage.getItem(SPOTIFY_STORAGE_KEYS.codeVerifier);
      const clientId = localStorage.getItem(SPOTIFY_STORAGE_KEYS.clientId);

      if (!verifier || !clientId || state !== savedState) {
        showSpotifyMessage('OAuth state mismatch. Please click Connect Spotify Account again.', 'error');
        return;
      }

      try {
        showSpotifyMessage('Completing Spotify login...', 'info');
        const body = new URLSearchParams({
          client_id: clientId,
          grant_type: 'authorization_code',
          code: code,
          redirect_uri: getRedirectUri(),
          code_verifier: verifier
        });

        const res = await fetch('https://accounts.spotify.com/api/token', {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: body.toString()
        });

        const data = await res.json();
        if (!res.ok || !data.access_token) {
          throw new Error(data.error_description || data.error || 'Token exchange failed');
        }

        localStorage.setItem(SPOTIFY_STORAGE_KEYS.accessToken, data.access_token);
        localStorage.setItem(SPOTIFY_STORAGE_KEYS.tokenExpiresAt, String(Date.now() + (data.expires_in || 3600) * 1000));
        localStorage.removeItem(SPOTIFY_STORAGE_KEYS.codeVerifier);
        localStorage.removeItem(SPOTIFY_STORAGE_KEYS.oauthState);

        await loadUserSpotifyProfileAndPlaylists(data.access_token);
      } catch (err) {
        showSpotifyMessage(`Spotify login error: ${escapeHTML(err.message)}`, 'error');
      }
    }

    async function loadUserSpotifyProfileAndPlaylists(token) {
      try {
        const [meRes, plRes] = await Promise.all([
          fetch('https://api.spotify.com/v1/me', { headers: { Authorization: `Bearer ${token}` } }),
          fetch('https://api.spotify.com/v1/me/playlists?limit=50', { headers: { Authorization: `Bearer ${token}` } })
        ]);

        let displayName = null;
        if (meRes.ok) {
          const me = await meRes.json();
          displayName = me.display_name || me.id;
        }
        updateSpotifyConnectionUI(displayName);

        if (plRes.ok) {
          const plData = await plRes.json();
          const select = document.getElementById('userPlaylistSelect');
          select.innerHTML = '<option value="">-- Select a playlist --</option>';
          for (const pl of (plData.items || [])) {
            if (!pl || !pl.id) continue;
            const total = pl.items?.total ?? pl.tracks?.total ?? '';
            const opt = document.createElement('option');
            opt.value = pl.id;
            opt.textContent = total !== '' ? `${pl.name} (${total} tracks)` : pl.name;
            select.appendChild(opt);
          }
        }
        showSpotifyMessage('Connected to Spotify! Paste any playlist URL above or pick one from your library.', 'success');
      } catch (err) {
        updateSpotifyConnectionUI();
      }
    }

    function loadSelectedUserPlaylist() {
      const playlistId = document.getElementById('userPlaylistSelect').value;
      if (!playlistId) return;
      document.getElementById('spotifyUrlInput').value = `https://open.spotify.com/playlist/${playlistId}`;
      handleImportSpotifyPlaylist();
    }

    // Fetch playlist via authenticated 2026 Spotify Web API (/playlists/{id}/items with fallback to /tracks)
    async function fetchTracksViaSpotifyAPI(playlistId, token) {
      let playlistName = '';
      const metaRes = await fetch(`https://api.spotify.com/v1/playlists/${playlistId}?fields=name`, {
        headers: { Authorization: `Bearer ${token}` }
      });
      if (metaRes.ok) {
        const meta = await metaRes.json();
        playlistName = meta.name || '';
      }

      const collected = [];
      let nextUrl = `https://api.spotify.com/v1/playlists/${playlistId}/items?limit=100`;
      let usedLegacyEndpoint = false;

      while (nextUrl) {
        const res = await fetch(nextUrl, {
          headers: { Authorization: `Bearer ${token}` }
        });

        if (!res.ok) {
          if (!usedLegacyEndpoint && (res.status === 404 || res.status === 400)) {
            usedLegacyEndpoint = true;
            nextUrl = `https://api.spotify.com/v1/playlists/${playlistId}/tracks?limit=100`;
            continue;
          }
          const errJson = await res.json().catch(() => ({}));
          throw new Error(errJson.error?.message || `Spotify API error (${res.status})`);
        }

        const page = await res.json();
        const entries = page.items || [];
        for (const entry of entries) {
          // 2026 schema uses entry.item; legacy uses entry.track
          const trackObj = entry?.item || entry?.track || entry;
          if (!trackObj || !trackObj.name) continue;
          const artists = Array.isArray(trackObj.artists)
            ? trackObj.artists.map(a => a.name).filter(Boolean).join(', ')
            : '';
          collected.push(artists ? `${trackObj.name} - ${artists}` : trackObj.name);
        }
        nextUrl = page.next || null;
      }

      return { playlistName, tracks: collected };
    }

    // No-login fallback for public playlists using Spotify Embed page data via CORS proxy
    async function fetchPublicPlaylistNoAuth(playlistId) {
      const embedUrl = `https://open.spotify.com/embed/playlist/${playlistId}`;
      const proxyUrls = [
        `https://api.allorigins.win/raw?url=${encodeURIComponent(embedUrl)}`,
        `https://corsproxy.io/?${encodeURIComponent(embedUrl)}`
      ];

      let htmlText = null;
      for (const proxy of proxyUrls) {
        try {
          const res = await fetch(proxy);
          if (res.ok) {
            const text = await res.text();
            if (text && text.includes('__NEXT_DATA__')) {
              htmlText = text;
              break;
            }
          }
        } catch (_) {
          // Try next proxy
        }
      }

      if (!htmlText) {
        throw new Error('Could not fetch public playlist without login. Connect your Spotify account below for reliable direct access.');
      }

      const match = htmlText.match(/<script id="__NEXT_DATA__" type="application\/json">([\s\S]*?)<\/script>/);
      if (!match) {
        throw new Error('Could not parse playlist metadata. Please connect your Spotify account below.');
      }

      const nextData = JSON.parse(match[1]);
      const entity = nextData?.props?.pageProps?.state?.data?.entity || {};
      const playlistName = entity.name || entity.title || '';
      const trackList = entity.trackList || [];

      const tracks = trackList
        .filter(t => t && t.title)
        .map(t => (t.subtitle ? `${t.title} - ${t.subtitle}` : t.title));

      if (!tracks.length) {
        throw new Error('No tracks found in that playlist (it may be private or empty).');
      }

      return { playlistName, tracks };
    }

    async function handleImportSpotifyPlaylist() {
      const rawUrl = document.getElementById('spotifyUrlInput').value;
      const playlistId = extractPlaylistId(rawUrl);

      if (!playlistId) {
        showSpotifyMessage('Please paste a valid Spotify playlist link (e.g., <code>https://open.spotify.com/playlist/...</code>).', 'error');
        return;
      }

      const btn = document.getElementById('btnFetchPlaylist');
      const originalLabel = btn.textContent;
      btn.disabled = true;
      btn.textContent = 'Loading...';
      showSpotifyMessage('Fetching tracks from Spotify...', 'info');

      try {
        const token = getValidSpotifyToken();
        const result = token
          ? await fetchTracksViaSpotifyAPI(playlistId, token)
          : await fetchPublicPlaylistNoAuth(playlistId);

        if (!result.tracks || result.tracks.length === 0) {
          throw new Error('The playlist returned 0 playable tracks.');
        }

        document.getElementById('songInput').value = result.tracks.join('\n');
        if (result.playlistName) {
          document.getElementById('cardSubtitleInput').value = result.playlistName;
        }
        updateSongStats();

        const cleanedCount = parseSongs().length;
        if (cleanedCount >= 24) {
          generateCards();
          showSpotifyMessage(
            `Loaded <strong>${cleanedCount} unique tracks</strong>${result.playlistName ? ` from <em>${escapeHTML(result.playlistName)}</em>` : ''} and generated ${generatedCards.length} cards!`,
            'success'
          );
        } else {
          showSpotifyMessage(
            `Loaded ${cleanedCount} tracks, but at least <strong>24 unique songs</strong> are needed to fill a 5&times;5 bingo card.`,
            'warn'
          );
        }
      } catch (err) {
        document.getElementById('spotifyAuthDetails').open = true;
        showSpotifyMessage(escapeHTML(err.message), 'error');
      } finally {
        btn.disabled = false;
        btn.textContent = originalLabel;
      }
    }

    // =========================================================
    // BINGO CARD PARSING, GENERATION & 2-UP PORTRAIT PRINTING
    // =========================================================
    function parseSongs() {
      const raw = document.getElementById('songInput').value;
      const stripArtist = document.getElementById('stripArtistCheckbox').checked;
      const lines = raw.split(/\r?\n/);
      const seen = new Set();
      const cleaned = [];

      for (let line of lines) {
        line = line.trim();
        if (!line) continue;
        line = line.replace(/^\d+[\.\)\-\s]+\s*/, '');
        line = line.replace(/\s+\d{1,2}:\d{2}$/, '');
        if (stripArtist && line.includes(' - ')) {
          line = line.split(' - ')[0].trim();
        }
        const key = line.toLowerCase();
        if (line && !seen.has(key)) {
          seen.add(key);
          cleaned.push(line);
        }
      }
      return cleaned;
    }

    function updateSongStats() {
      const songs = parseSongs();
      const badge = document.getElementById('songCountBadge');
      badge.textContent = `${songs.length} unique songs`;
      if (songs.length < 24) {
        badge.className = 'text-xs font-semibold bg-rose-100 text-rose-800 px-2.5 py-1 rounded-full';
      } else {
        badge.className = 'text-xs font-semibold bg-emerald-100 text-emerald-800 px-2.5 py-1 rounded-full';
      }
    }

    function loadSampleSongs() {
      const textarea = document.getElementById('songInput');
      textarea.value = SAMPLE_SONGS.join('\n');
      document.getElementById('cardSubtitleInput').value = "60s, 70s & 80s Classics";
      updateSongStats();
    }

    function clearSongs() {
      document.getElementById('songInput').value = '';
      updateSongStats();
    }

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function generateCards() {
      const songs = parseSongs();
      if (songs.length < 24) {
        alert(`Please provide at least 24 unique songs (currently ${songs.length}).`);
        return;
      }

      const count = Math.max(1, Math.min(500, parseInt(document.getElementById('cardCountInput').value, 10) || 100));
      const freeText = (document.getElementById('freeTextInput').value || 'FREE').trim();
      const title = (document.getElementById('cardTitleInput').value || 'MUSIC BINGO').trim();
      const subtitle = (document.getElementById('cardSubtitleInput').value || '').trim();

      currentSongs = songs;
      const cards = [];
      const signatures = new Set();
      let attempts = 0;
      const maxAttempts = count * 25;

      while (cards.length < count && attempts < maxAttempts) {
        attempts++;
        const picked = shuffleArray(songs).slice(0, 24);
        const sig = picked.join('|');
        if (signatures.has(sig)) continue;
        signatures.add(sig);

        const cells = [];
        let idx = 0;
        for (let i = 0; i < 25; i++) {
          if (i === 12) {
            cells.push({ text: freeText, isFree: true });
          } else {
            cells.push({ text: picked[idx++], isFree: false });
          }
        }
        cards.push({
          id: String(cards.length + 1).padStart(3, '0'),
          title,
          subtitle,
          cells
        });
      }

      generatedCards = cards;
      currentPage = 0;
      renderPreview();
      renderPrintContainer();
    }

    function escapeHTML(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function getFontSizeClass(text, isPrint = false) {
      const len = text.length;
      if (isPrint) {
        if (len <= 13) return 'text-[16px] leading-[1.08]';
        if (len <= 22) return 'text-[14.5px] leading-[1.06]';
        if (len <= 32) return 'text-[13px] leading-[1.05]';
        if (len <= 42) return 'text-[11.75px] leading-[1.04]';
        return 'text-[10.75px] leading-[1.03]';
      }
      if (len <= 13) return 'text-[15.5px] leading-[1.1]';
      if (len <= 22) return 'text-[14px] leading-[1.08]';
      if (len <= 32) return 'text-[12.5px] leading-[1.06]';
      if (len <= 42) return 'text-[11.5px] leading-[1.05]';
      return 'text-[10.5px] leading-[1.04]';
    }

    function buildCardHTML(card, isPrint = false) {
      const headers = ['B', 'I', 'N', 'G', 'O'];
      const headerCells = headers.map(letter => `
        <div class="bg-slate-900 text-white font-black text-center rounded text-[16px] tracking-widest flex items-center justify-center">
          ${letter}
        </div>
      `).join('');

      const gridCells = card.cells.map(cell => {
        if (cell.isFree) {
          return `
            <div class="bg-indigo-600 text-white font-black rounded flex flex-col items-center justify-center text-center p-1 border border-indigo-700">
              <span class="text-[18px] tracking-wider">${escapeHTML(cell.text)}</span>
            </div>
          `;
        }
        const sizeCls = getFontSizeClass(cell.text, isPrint);
        return `
          <div class="bg-slate-50 text-slate-950 font-extrabold rounded border border-slate-400 flex items-center justify-center text-center px-1 py-0.5 overflow-hidden break-words ${sizeCls}">
            <span>${escapeHTML(cell.text)}</span>
          </div>
        `;
      }).join('');

      const containerClass = isPrint
        ? 'bingo-card-print'
        : 'border-2 border-slate-800 rounded-lg p-2.5 bg-white flex flex-col justify-between h-full';

      const gridClass = isPrint
        ? 'bingo-grid-print'
        : 'grid grid-cols-5 grid-rows-[26px_repeat(5,minmax(0,1fr))] gap-1 flex-1 mt-1';

      return `
        <div class="${containerClass}">
          <div class="flex items-baseline justify-between border-b-2 border-slate-300 pb-0.5">
            <div class="flex items-baseline gap-2">
              <span class="font-black text-[20px] tracking-tight text-slate-900 leading-none">${escapeHTML(card.title)}</span>
              ${card.subtitle ? `<span class="text-[13px] font-semibold text-slate-600 leading-none">${escapeHTML(card.subtitle)}</span>` : ''}
            </div>
            <span class="text-[14px] font-mono font-extrabold text-slate-800 leading-none">Card #${card.id}</span>
          </div>
          <div class="${gridClass}">
            ${headerCells}
            ${gridCells}
          </div>
        </div>
      `;
    }

    function buildCutLineHTML() {
      return `
        <div class="cut-line-wrapper my-1 relative flex items-center justify-center h-5">
          <div class="cut-line-dash w-full border-t-2 border-dashed border-slate-500"></div>
          <span class="cut-line-badge bg-white px-3 text-[11px] font-extrabold tracking-widest text-slate-700 uppercase">
            &#9986; CUT HERE
          </span>
        </div>
      `;
    }

    function setPreviewMode(mode) {
      previewMode = mode;
      currentPage = 0;
      const btnSheet = document.getElementById('btnModeSheet');
      const btnSingle = document.getElementById('btnModeSingle');
      if (mode === 'sheet') {
        btnSheet.className = 'px-3 py-1.5 rounded-md bg-white shadow-sm text-indigo-700 cursor-pointer';
        btnSingle.className = 'px-3 py-1.5 rounded-md text-slate-600 hover:text-slate-900 cursor-pointer';
      } else {
        btnSingle.className = 'px-3 py-1.5 rounded-md bg-white shadow-sm text-indigo-700 cursor-pointer';
        btnSheet.className = 'px-3 py-1.5 rounded-md text-slate-600 hover:text-slate-900 cursor-pointer';
      }
      renderPreview();
    }

    function getTotalPages() {
      if (!generatedCards.length) return 0;
      return previewMode === 'sheet'
        ? Math.ceil(generatedCards.length / 2)
        : generatedCards.length;
    }

    function prevPage() {
      const total = getTotalPages();
      if (!total) return;
      currentPage = (currentPage - 1 + total) % total;
      renderPreview();
    }

    function nextPage() {
      const total = getTotalPages();
      if (!total) return;
      currentPage = (currentPage + 1) % total;
      renderPreview();
    }

    function renderPreview() {
      const stage = document.getElementById('previewStage');
      const indicator = document.getElementById('pageIndicator');
      const summary = document.getElementById('deckSummaryText');

      if (!generatedCards.length) {
        stage.innerHTML = '<p class="text-sm text-slate-500 text-center py-12">No cards generated yet.</p>';
        indicator.textContent = 'Page 0 of 0';
        return;
      }

      const totalSheets = Math.ceil(generatedCards.length / 2);
      summary.textContent = `${generatedCards.length} unique extra-large-print cards across ${totalSheets} portrait print pages (2 cards/page)`;

      if (previewMode === 'sheet') {
        indicator.textContent = `Portrait Sheet ${currentPage + 1} of ${totalSheets}`;
        const topCard = generatedCards[currentPage * 2];
        const bottomCard = generatedCards[currentPage * 2 + 1];

        stage.innerHTML = `
          <div class="sheet-preview-box">
            <div class="flex-1 flex flex-col min-h-0">${buildCardHTML(topCard, false)}</div>
            ${bottomCard ? buildCutLineHTML() : '<div class="h-5"></div>'}
            <div class="flex-1 flex flex-col min-h-0">
              ${bottomCard ? buildCardHTML(bottomCard, false) : '<div class="h-full border border-dashed border-slate-200 rounded-lg flex items-center justify-center text-xs text-slate-400">Blank bottom half (odd card count)</div>'}
            </div>
          </div>
        `;
      } else {
        indicator.textContent = `Card ${currentPage + 1} of ${generatedCards.length}`;
        const card = generatedCards[currentPage];
        stage.innerHTML = `
          <div class="max-w-lg mx-auto h-[500px]">
            ${buildCardHTML(card, false)}
          </div>
        `;
      }
    }

    function renderPrintContainer() {
      const container = document.getElementById('printContainer');
      const sheets = [];

      for (let i = 0; i < generatedCards.length; i += 2) {
        const topCard = generatedCards[i];
        const bottomCard = generatedCards[i + 1];

        sheets.push(`
          <div class="print-sheet">
            ${buildCardHTML(topCard, true)}
            ${bottomCard ? buildCutLineHTML() : '<div style="height:0.28in;"></div>'}
            ${bottomCard ? buildCardHTML(bottomCard, true) : '<div style="height:5.06in;"></div>'}
          </div>
        `);
      }

      container.innerHTML = sheets.join('');
    }

    function exportStandaloneHTML() {
      if (!generatedCards.length) {
        alert('Generate cards first before exporting.');
        return;
      }
      const printBody = document.getElementById('printContainer').innerHTML;
      const docTitle = escapeHTML(generatedCards[0].title || 'Music Bingo Cards');
      const standalone = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>${docTitle} - Printable 2-Up Portrait Extra-Large Print Sheets</title>
  <script src="https://cdn.tailwindcss.com"><\/script>
  <style>
    @page {
      size: portrait;
      margin: 0.2in;
    }
    body {
      background: #ffffff;
      margin: 0;
      padding: 0;
      font-family: ui-sans-serif, system-ui, -apple-system, sans-serif;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
    }
    .print-sheet {
      width: 100%;
      height: 10.55in;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      page-break-after: always;
      break-inside: avoid;
      box-sizing: border-box;
    }
    .print-sheet:last-child {
      page-break-after: auto;
    }
    .bingo-card-print {
      height: 5.06in;
      width: 100%;
      border: 2.5px solid #1e293b;
      border-radius: 8px;
      padding: 6px 10px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-sizing: border-box;
      background: #ffffff;
    }
    .bingo-grid-print {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      grid-template-rows: 26px repeat(5, minmax(0, 1fr));
      gap: 2.5px;
      flex: 1;
      margin-top: 4px;
    }
    .cut-line-wrapper {
      width: 100%;
      height: 0.28in;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }
    .cut-line-dash {
      width: 100%;
      border-top: 2px dashed #64748b;
    }
    .cut-line-badge {
      position: absolute;
      background: #ffffff;
      padding: 0 12px;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.14em;
      color: #334155;
      text-transform: uppercase;
    }
  </style>
</head>
<body>
  ${printBody}
</body>
</html>`;

      const blob = new Blob([standalone], { type: 'text/html' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'music-bingo-2up-portrait-xl-titles.html';
      a.click();
      URL.revokeObjectURL(url);
    }

    function exportCallSheetCSV() {
      if (!currentSongs.length) {
        alert('Generate cards first before exporting the call sheet.');
        return;
      }
      const randomized = shuffleArray(currentSongs);
      const alphabetical = [...currentSongs].sort((a, b) => a.localeCompare(b));
      const rows = ['"Call Order","Randomized Playlist Order","Alphabetical Lookup"'];
      for (let i = 0; i < currentSongs.length; i++) {
        const rSong = (randomized[i] || '').replace(/"/g, '""');
        const aSong = (alphabetical[i] || '').replace(/"/g, '""');
        rows.push(`${i + 1},"${rSong}","${aSong}"`);
      }
      const blob = new Blob([rows.join('\n')], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'music-bingo-host-call-sheet.csv';
      a.click();
      URL.revokeObjectURL(url);
    }

    window.addEventListener('DOMContentLoaded', async () => {
      document.getElementById('redirectUriDisplay').value = getRedirectUri();
      if (window.location.protocol === 'file:') {
        document.getElementById('fileProtocolWarning').classList.remove('hidden');
      }

      const savedClientId = localStorage.getItem(SPOTIFY_STORAGE_KEYS.clientId);
      if (savedClientId) {
        document.getElementById('spotifyClientIdInput').value = savedClientId;
      }

      loadSampleSongs();
      generateCards();

      await handleSpotifyOAuthCallback();
      const validToken = getValidSpotifyToken();
      if (validToken) {
        await loadUserSpotifyProfileAndPlaylists(validToken);
      } else {
        updateSpotifyConnectionUI();
      }
    });
  </script>
</body>
</html>


