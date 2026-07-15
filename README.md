<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[Salatiel Carmona] — Growth, Tech & Commercial Strategy</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Inter:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#16181A;
    --ink-soft:#3A3D40;
    --paper:#EFEDE6;
    --paper-raised:#F7F5F0;
    --line:#C9C4B8;
    --red:#B3202D;
    --red-deep:#7E1620;
    --steel:#3D5568;
  }
  *{box-sizing:border-box;margin:0;padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--paper);
    color:var(--ink);
    font-family:'Inter',sans-serif;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  a{color:inherit;}
  .wrap{max-width:920px;margin:0 auto;padding:0 32px;}
  .eyebrow{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--ink-soft);
  }
  h1,h2,h3{font-family:'Fraunces',serif;font-weight:600;letter-spacing:-0.01em;}

  /* ---------- NAV ---------- */
  header{
    position:sticky;top:0;z-index:10;
    background:rgba(239,237,230,0.92);
    backdrop-filter:blur(6px);
    border-bottom:1px solid var(--line);
  }
  nav.wrap{
    display:flex;align-items:center;justify-content:space-between;
    padding-top:18px;padding-bottom:18px;
  }
  .brand{
    font-family:'Fraunces',serif;font-weight:600;font-size:19px;
  }
  .navlinks{display:flex;gap:28px;font-family:'IBM Plex Mono',monospace;font-size:12px;letter-spacing:0.06em;text-transform:uppercase;}
  .navlinks a{text-decoration:none;color:var(--ink-soft);border-bottom:1px solid transparent;padding-bottom:2px;transition:border-color .15s;}
  .navlinks a:hover{border-color:var(--red);color:var(--ink);}

  /* ---------- HERO ---------- */
  .hero{padding:88px 0 72px;}
  .hero .eyebrow{margin-bottom:22px;}
  .hero h1{
    font-size:clamp(34px,5vw,54px);
    line-height:1.08;
    max-width:14ch;
    margin-bottom:28px;
  }
  .hero h1 em{font-style:italic;color:var(--red);}
  .hero-bio{
    font-size:18px;
    color:var(--ink-soft);
    max-width:56ch;
    margin-bottom:14px;
  }
  .hero-bio strong{color:var(--ink);font-weight:600;}
  .tags{display:flex;flex-wrap:wrap;gap:10px;margin-top:28px;}
  .tag{
    font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.06em;text-transform:uppercase;
    border:1px solid var(--line);padding:6px 12px;color:var(--ink-soft);
  }

  /* ---------- SECTION SHELL ---------- */
  section{padding:64px 0;border-top:1px solid var(--line);}
  .section-head{display:flex;align-items:baseline;justify-content:space-between;margin-bottom:36px;flex-wrap:wrap;gap:8px;}
  .section-head h2{font-size:28px;}
  .section-head .eyebrow{color:var(--red);}

  /* ---------- FOCUS AREAS ---------- */
  .focus-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:1px;background:var(--line);border:1px solid var(--line);}
  .focus-card{background:var(--paper-raised);padding:26px 24px;}
  .focus-card h3{font-size:18px;margin-bottom:10px;}
  .focus-card p{font-size:14.5px;color:var(--ink-soft);}

  /* ---------- ATTRIBUTES ---------- */
  .attr-list{display:grid;grid-template-columns:1fr 1fr;gap:36px 48px;}
  .attr-item{border-left:2px solid var(--red);padding-left:18px;}
  .attr-item h3{font-size:16.5px;margin-bottom:8px;}
  .attr-item p{font-size:14.5px;color:var(--ink-soft);}
  @media(max-width:640px){.attr-list{grid-template-columns:1fr;}}

  /* ---------- 2023 LEDGER (signature element) ---------- */
  .ledger{
    position:relative;
    background:var(--paper-raised);
    border:1px solid var(--ink);
    padding:36px 40px;
  }
  .ledger-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:22px;flex-wrap:wrap;gap:16px;}
  .ledger-title{font-family:'IBM Plex Mono',monospace;font-size:13px;letter-spacing:0.08em;text-transform:uppercase;color:var(--ink-soft);}
  .stamp{
    font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.08em;text-transform:uppercase;
    color:var(--red);border:1px solid var(--red);padding:6px 12px;
    transform:rotate(-2deg);white-space:nowrap;
  }
  .ledger-lead{font-size:16px;color:var(--ink-soft);max-width:60ch;margin-bottom:26px;}
  .ledger-rows{border-top:1px solid var(--line);}
  .ledger-row{
    display:flex;justify-content:space-between;align-items:baseline;
    padding:16px 0;border-bottom:1px solid var(--line);gap:16px;flex-wrap:wrap;
  }
  .ledger-label{font-size:14.5px;color:var(--ink-soft);max-width:46ch;}
  .ledger-value{font-family:'IBM Plex Mono',monospace;font-size:22px;font-weight:500;color:var(--ink);white-space:nowrap;}

  /* ---------- CONTACT ---------- */
  .contact-wrap{display:grid;grid-template-columns:1fr 1.2fr;gap:48px;}
  @media(max-width:700px){.contact-wrap{grid-template-columns:1fr;}}
  .contact-note p{font-size:14.5px;color:var(--ink-soft);margin-bottom:14px;}
  .contact-note .admin-note{
    font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--steel);
    border-left:2px solid var(--steel);padding-left:14px;margin-top:20px;
  }
  form{display:flex;flex-direction:column;gap:14px;}
  label{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.06em;text-transform:uppercase;color:var(--ink-soft);}
  input,textarea{
    font-family:'Inter',sans-serif;font-size:15px;color:var(--ink);
    background:var(--paper-raised);border:1px solid var(--line);
    padding:12px 14px;width:100%;outline:none;
  }
  input:focus,textarea:focus{border-color:var(--red);}
  textarea{resize:vertical;min-height:110px;}
  button{
    font-family:'IBM Plex Mono',monospace;font-size:13px;letter-spacing:0.06em;text-transform:uppercase;
    background:var(--ink);color:var(--paper);border:1px solid var(--ink);
    padding:14px 20px;cursor:pointer;transition:background .15s;align-self:flex-start;
  }
  button:hover{background:var(--red);border-color:var(--red);}

  /* ---------- FOOTER ---------- */
  footer{border-top:1px solid var(--line);padding:32px 0;}
  footer .wrap{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;}
  footer p{font-family:'IBM Plex Mono',monospace;font-size:11.5px;color:var(--ink-soft);}
</style>
</head>
<body>

<header>
  <nav class="wrap">
    <div class="brand">[Your Name]</div>
    <div class="navlinks">
      <a href="#focus">Focus</a>
      <a href="#attributes">Approach</a>
      <a href="#2023">2023</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>
</header>

<!-- ============ HERO / MINI-BIO ============ -->
<section class="hero wrap" style="border-top:none;">
  <p class="eyebrow">Growth · Tech · Marketing · Sales · Customer Service</p>
  <h1>I turn ambiguity into <em>revenue</em>.</h1>
  <p class="hero-bio"><strong>[Your Name]</strong> builds growth engines where strategy, technology, and execution are forced to agree. A decade spent moving between the boardroom and the front line — closing deals, shipping product, and rebuilding the systems that connect them.</p>
  <p class="hero-bio">I don't optimize one function in isolation. I engineer how growth, tech, marketing, sales, and service compound into each other — and I hold every number I put my name to.</p>
  <div class="tags">
    <span class="tag">Growth Strategy</span>
    <span class="tag">Revenue Systems</span>
    <span class="tag">Go-To-Market</span>
    <span class="tag">Customer Retention</span>
  </div>
</section>

<!-- ============ FOCUS AREAS ============ -->
<section id="focus" class="wrap">
  <div class="section-head">
    <h2>Where I operate</h2>
    <p class="eyebrow">Core focus areas</p>
  </div>
  <div class="focus-grid">
    <div class="focus-card">
      <h3>Growth</h3>
      <p>Diagnosing where a business is leaking opportunity, then building the roadmap and the mechanisms to close the gap — not just the recommendation deck.</p>
    </div>
    <div class="focus-card">
      <h3>Tech</h3>
      <p>Fluent enough in the systems layer — CRM, automation, data — to make technology a growth lever instead of a bottleneck teams work around.</p>
    </div>
    <div class="focus-card">
      <h3>Marketing</h3>
      <p>Positioning and demand strategy that earns attention on merit, tied directly to pipeline rather than treated as a cost center to defend.</p>
    </div>
    <div class="focus-card">
      <h3>Sales</h3>
      <p>Building and running the sales motion itself — territory design, pipeline discipline, and the deal work that turns interest into signed revenue.</p>
    </div>
    <div class="focus-card">
      <h3>Customer Service</h3>
      <p>Treating retention as a growth channel, not a support function — the difference between a customer who renews and one who advocates.</p>
    </div>
  </div>
</section>

<!-- ============ ATTRIBUTES ============ -->
<section id="attributes" class="wrap">
  <div class="section-head">
    <h2>How I work</h2>
    <p class="eyebrow">Professional attributes</p>
  </div>
  <div class="attr-list">
    <div class="attr-item">
      <h3>Problem-solving as instinct</h3>
      <p>I don't wait for a framework to tell me a problem is solvable. I take it apart, find the actual constraint, and build a path through it — quickly, and usually before anyone asks me to.</p>
    </div>
    <div class="attr-item">
      <h3>Intellectual curiosity</h3>
      <p>I ask why one level deeper than is comfortable. That habit is what surfaces the real driver behind a stalled deal, a churned account, or a channel that's quietly stopped working.</p>
    </div>
    <div class="attr-item">
      <h3>Adaptability under pressure</h3>
      <p>Markets shift, priorities move, and the plan on Monday rarely survives to Friday intact. I re-route without losing momentum — and without treating change as a crisis.</p>
    </div>
    <div class="attr-item">
      <h3>Perspective from range</h3>
      <p>Having sat inside growth, tech, marketing, sales, and service, I see the connective tissue between functions that specialists miss — and I bring that range to every room I'm in.</p>
    </div>
  </div>
</section>

<!-- ============ 2023 HIGHLIGHT ============ -->
<section id="2023" class="wrap">
  <div class="section-head">
    <h2>The 2023 record</h2>
    <p class="eyebrow">Performance highlight</p>
  </div>
  <div class="ledger">
    <div class="ledger-top">
      <p class="ledger-title">FY2023 — Scaling sales, deepening loyalty</p>
      <span class="stamp">Verified · 2023</span>
    </div>
    <p class="ledger-lead">2023 was the year the strategy stopped being a slide and started being a number. I scaled sales performance and built customer loyalty that outlasted the deal — the two results I put ahead of everything else.</p>
    <div class="ledger-rows">
      <div class="ledger-row">
        <span class="ledger-label">Year-over-year sales growth delivered</span>
        <span class="ledger-value">+[XX]%</span>
      </div>
      <div class="ledger-row">
        <span class="ledger-label">Customer retention / renewal rate</span>
        <span class="ledger-value">[XX]%</span>
      </div>
      <div class="ledger-row">
        <span class="ledger-label">New accounts opened and onboarded</span>
        <span class="ledger-value">[XXX]</span>
      </div>
      <div class="ledger-row">
        <span class="ledger-label">Net promoter / customer satisfaction score</span>
        <span class="ledger-value">[XX]</span>
      </div>
    </div>
  </div>
</section>

<!-- ============ CONTACT ============ -->
<section id="contact" class="wrap">
  <div class="section-head">
    <h2>Get in touch</h2>
    <p class="eyebrow">Contact</p>
  </div>
  <div class="contact-wrap">
    <div class="contact-note">
      <p>If you're building something that needs growth, sales, or commercial leadership — I want to hear about it. Send a message directly and I'll respond personally.</p>
      <p>[your.email@example.com] · [LinkedIn URL] · [City, if relevant]</p>
      <p class="admin-note">This site is maintained solely by [Salatiel Carmona]. Messages sent below reach me directly; site content is administered exclusively by me and is not editable by visitors.</p>
    </div>
    <form id="contactForm">
      <div>
        <label for="name">Name</label>
        <input type="text" id="name" name="name" required>
      </div>
      <div>
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required>
      </div>
      <div>
        <label for="message">Message</label>
        <textarea id="message" name="message" required></textarea>
      </div>
      <button type="submit">Send message</button>
    </form>
  </div>
</section>

<footer>
  <div class="wrap">
    <p>© 2026 [Salatiel Carmona]. All rights reserved.</p>
    <p>Site content administered exclusively by [Salatiel Carmona].</p>
  </div>
</footer>

<script>
  // Static-safe contact handling: opens the visitor's mail client pre-filled.
  // For a live inbox without exposing your own client-side code to editing,
  // swap this for a form-handling service (e.g. Formspree, Web3Forms) —
  // point the <form> "action" at their endpoint and remove this script.
  // Either way, site content stays 100% under your sole administrative control:
  // visitors can only send a message, never alter the page.
  document.getElementById('contactForm').addEventListener('submit', function(e){
    e.preventDefault();
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;
    const message = document.getElementById('message').value;
    const subject = encodeURIComponent('Website inquiry from ' + name);
    const body = encodeURIComponent(message + '\n\n— ' + name + ' (' + email + ')');
    window.location.href = 'mailto:your.email@example.com?subject=' + subject + '&body=' + body;
  });
</script>

</body>
</html> personal-website 
