<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ringkasan Materi: Unit 1 &amp; Unit 2</title>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
      --primary: #4f46e5;
      --primary-soft: #eef2ff;
      --accent: #0d9488;
      --accent-soft: #f0fdfa;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 1080px;
      margin: 0 auto;
    }

    header {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.75rem;
      margin-bottom: 1.5rem;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05);
    }

    header h1 {
      font-size: 1.65rem;
      margin-bottom: 0.5rem;
      color: var(--text);
    }

    header p {
      color: var(--muted);
      font-size: 0.98rem;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-top: 1.25rem;
    }

    .filter-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 0.5rem 1rem;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .filter-btn.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
    }

    .unit-section {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.5rem;
      margin-bottom: 1.75rem;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05);
    }

    .unit-section.hidden {
      display: none;
    }

    .unit-header {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      justify-content: space-between;
      gap: 0.5rem;
      margin-bottom: 1rem;
      padding-bottom: 0.75rem;
      border-bottom: 1px solid var(--border);
    }

    .unit-title {
      font-size: 1.3rem;
      color: var(--primary);
    }

    .unit-2 .unit-title {
      color: var(--accent);
    }

    .unit-desc {
      font-size: 0.92rem;
      color: var(--muted);
    }

    .table-wrapper {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 760px;
      font-size: 0.92rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 0.75rem 0.85rem;
      text-align: left;
      vertical-align: top;
    }

    th {
      background-color: var(--primary-soft);
      color: var(--text);
      font-weight: 700;
    }

    .unit-2 th {
      background-color: var(--accent-soft);
    }

    tr:nth-child(even) td {
      background-color: #fcfcfd;
    }

    .lesson-code {
      font-weight: 700;
      display: inline-block;
      margin-right: 0.35rem;
      color: var(--text);
    }

    .empty {
      color: #94a3b8;
      font-style: italic;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Penjelasan &amp; Ringkasan Materi: Unit 1 &amp; Unit 2</h1>
      <p>
        Halaman ini merangkum struktur materi pembelajaran dari gambar silabus yang mencakup
        <strong>Unit 1 (Outstanding people)</strong> dan <strong>Unit 2 (Survival)</strong> ke dalam lima komponen:
        tujuan pembelajaran, tata bahasa (<em>Grammar</em>), kosakata (<em>Vocabulary</em>), pelafalan (<em>Pronunciation</em>),
        serta bahasa sehari-hari (<em>Everyday English</em>).
      </p>
      <div class="controls" role="group" aria-label="Filter Unit">
        <button class="filter-btn active" data-filter="all">Semua Unit</button>
        <button class="filter-btn" data-filter="unit-1">Unit 1: Outstanding people</button>
        <button class="filter-btn" data-filter="unit-2">Unit 2: Survival</button>
      </div>
    </header>

    <!-- UNIT 1 -->
    <section class="unit-section unit-1" data-unit="unit-1">
      <div class="unit-header">
        <h2 class="unit-title">Unit 1: Outstanding people</h2>
        <span class="unit-desc">Fokus membahas tokoh inspiratif, tantangan, menjelaskan instruksi, dan menulis artikel.</span>
      </div>
      <div class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>Lesson and objective</th>
              <th>Grammar</th>
              <th>Vocabulary</th>
              <th>Pronunciation</th>
              <th>Everyday English</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><span class="lesson-code">Getting started</span> Discuss meeting famous people</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">1A</span> Discuss people you admire</td>
              <td>Review of tenses</td>
              <td>Character adjectives</td>
              <td>The letter <em>e</em>; Word stress</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">1B</span> Discuss a challenge</td>
              <td class="empty">-</td>
              <td>Trying and succeeding</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">1C</span> Explain what to do and check understanding</td>
              <td>Questions</td>
              <td class="empty">-</td>
              <td>Rapid speech</td>
              <td>Breaking off a conversation; Explaining and checking understanding</td>
            </tr>
            <tr>
              <td><span class="lesson-code">1D</span> Write an article</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">Review and extension</span> More practice</td>
              <td class="empty">-</td>
              <td>WORDPOWER <em>make</em></td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- UNIT 2 -->
    <section class="unit-section unit-2" data-unit="unit-2">
      <div class="unit-header">
        <h2 class="unit-title">Unit 2: Survival</h2>
        <span class="unit-desc">Fokus menghadapi bencana alam, situasi berbahaya, saran keselamatan, pujian, dan panduan leaflet.</span>
      </div>
      <div class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>Lesson and objective</th>
              <th>Grammar</th>
              <th>Vocabulary</th>
              <th>Pronunciation</th>
              <th>Everyday English</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><span class="lesson-code">Getting started</span> Discuss coping with natural disasters</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">2A</span> Discuss dangerous situations</td>
              <td>Narrative tenses</td>
              <td>Expressions with <em>get</em></td>
              <td>Sound and spelling: <em>g</em></td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">2B</span> Give advice on avoiding danger</td>
              <td class="empty">-</td>
              <td>Animals and the environment</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">2C</span> Give and respond to compliments</td>
              <td>Future time clauses and conditionals</td>
              <td class="empty">-</td>
              <td>Intonation in question tags</td>
              <td>Agreeing using question tags; Giving compliments and responding</td>
            </tr>
            <tr>
              <td><span class="lesson-code">2D</span> Write guidelines in a leaflet</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
            <tr>
              <td><span class="lesson-code">Review and extension</span> More practice</td>
              <td class="empty">-</td>
              <td>WORDPOWER <em>face</em></td>
              <td class="empty">-</td>
              <td class="empty">-</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <footer>
      Dibuat untuk dokumentasi materi pembelajaran di GitHub.
    </footer>
  </div>

  <script>
    const buttons = document.querySelectorAll(".filter-btn");
    const sections = document.querySelectorAll(".unit-section");

    buttons.forEach((btn) => {
      btn.addEventListener("click", () => {
        const filter = btn.dataset.filter;

        buttons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");

        sections.forEach((sec) => {
          const match = filter === "all" || sec.dataset.unit === filter;
          sec.classList.toggle("hidden", !match);
        });
      });
    });
  </script>
</body>
</html>
