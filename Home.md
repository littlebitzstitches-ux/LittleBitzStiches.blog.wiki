Welcome to the LittleBitzStiches.blog wiki!
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Little Bitz Stiches – Embroidery & Sewing Services</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      --primary: #b565a7;
      --primary-dark: #8a427f;
      --bg: #fffafc;
      --text: #222;
      --muted: #555;
      --card-bg: #ffffff;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    a { text-decoration: none; color: inherit; }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(255, 250, 252, 0.95);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(0,0,0,0.05);
    }

    .nav {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0.75rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-weight: 700;
      font-size: 1.1rem;
      display: flex;
      align-items: center;
      gap: 0.4rem;
    }

    .logo span.icon {
      width: 24px;
      height: 24px;
      border-radius: 999px;
      border: 2px solid var(--primary);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.75rem;
    }

    .nav-links {
      display: flex;
      gap: 1rem;
      font-size: 0.95rem;
    }

    .nav-links a {
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
    }

    .nav-links a:hover {
      background: rgba(181, 101, 167, 0.1);
    }

    .btn-primary, .btn-outline {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.6rem 1.2rem;
      border-radius: 999px;
      border: 1px solid transparent;
      font-size: 0.95rem;
      cursor: pointer;
      transition: all 0.18s ease;
      white-space: nowrap;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      border-color: var(--primary-dark);
    }

    .btn-outline {
      border-color: var(--primary);
      color: var(--primary-dark);
      background: transparent;
    }

    .btn-outline:hover {
      background: rgba(181, 101, 167, 0.08);
    }

    .hero {
      max-width: 1100px;
      margin: 1.5rem auto 2.5rem;
      padding: 1rem 1.25rem 0;
      display: grid;
      grid-template-columns: minmax(0, 1.5fr) minmax(0, 1.2fr);
      gap: 2rem;
      align-items: center;
    }

    .hero-text h1 {
      font-size: clamp(2rem, 3vw, 2.6rem);
      line-height: 1.1;
      margin-bottom: 0.75rem;
    }

    .hero-text h1 span {
      color: var(--primary-dark);
    }

    .hero-text p {
      color: var(--muted);
      max-width: 30rem;
      margin-bottom: 1rem;
    }

    .hero-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.25rem;
      font-size: 0.8rem;
      color: var(--muted);
    }

    .hero-badge {
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
      background: #fff;
      border: 1px dashed rgba(181, 101, 167, 0.5);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      align-items: center;
    }

    .hero-note {
      font-size: 0.8rem;
      color: var(--muted);
      margin-top: 0.5rem;
    }

    .hero-image {
      position: relative;
      padding: 1.5rem;
    }

    .mock-card {
      background: var(--card-bg);
      border-radius: 1.25rem;
      box-shadow: 0 18px 45px rgba(0,0,0,0.08);
      padding: 1.25rem;
      border: 1px solid rgba(0,0,0,0.03);
    }

    .mock-title {
      font-size: 0.95rem;
      font-weight: 600;
      margin-bottom: 0.75rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .mock-tag {
      font-size: 0.7rem;
      padding: 0.15rem 0.5rem;
      border-radius: 999px;
      background: rgba(181, 101, 167, 0.1);
      color: var(--primary-dark);
    }

    .mock-fields {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 0.5rem;
      font-size: 0.8rem;
      color: var(--muted);
    }

    .mock-label {
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      margin-bottom: 0.1rem;
    }

    .mock-value {
      font-weight: 500;
      color: var(--text);
    }

    .mock-price {
      margin-top: 0.75rem;
      padding-top: 0.75rem;
      border-top: 1px dashed rgba(0,0,0,0.08);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
    }

    .mock-price span.amount {
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--primary-dark);
    }

    section {
      padding: 2rem 1.25rem;
    }

    .section-inner {
      max-width: 1100px;
      margin: 0 auto;
    }

    .section-title {
      font-size: 1.4rem;
      margin-bottom: 0.75rem;
    }

    .section-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 1.5rem;
      max-width: 34rem;
    }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1rem;
    }

    .card {
      background: var(--card-bg);
      border-radius: 1rem;
      padding: 1rem;
      box-shadow: 0 10px 25px rgba(0,0,0,0.04);
      border: 1px solid rgba(0,0,0,0.03);
    }

    .card h3 {
      font-size: 1rem;
      margin-bottom: 0.35rem;
    }

    .pill {
      display: inline-block;
      font-size: 0.7rem;
      padding: 0.15rem 0.5rem;
      border-radius: 999px;
      background: rgba(181, 101, 167, 0.1);
      color: var(--primary-dark);
      margin-bottom: 0.4rem;
    }

    .card p {
      font-size: 0.9rem;
      color: var(--muted);
      margin-bottom: 0.5rem;
    }

    .price-line {
      font-size: 0.85rem;
      color: var(--text);
      margin: 0.1rem 0;
    }

    .process-steps {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 0.75rem;
    }

    .step {
      font-size: 0.85rem;
      background: #fff;
      border-radius: 0.9rem;
      padding: 0.75rem;
      border: 1px dashed rgba(0,0,0,0.08);
    }

    .step-number {
      width: 1.6rem;
      height: 1.6rem;
      border-radius: 999px;
      background: var(--primary);
      color: #fff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      margin-bottom: 0.35rem;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 0.75rem;
      margin-top: 0.75rem;
    }

    .gallery-item {
      aspect-ratio: 4 / 3;
      border-radius: 0.9rem;
      border: 1px dashed rgba(181, 101, 167, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      color: var(--muted);
      background: #fff;
      text-align: center;
      padding: 0.4rem;
    }

    .two-column {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
      gap: 1.5rem;
    }

    .contact-card {
      background: #fff;
      border-radius: 1rem;
      padding: 1.25rem;
      box-shadow: 0 10px 25px rgba(0,0,0,0.04);
      border: 1px solid rgba(0,0,0,0.03);
    }

    .contact-card form {
      display: grid;
      gap: 0.6rem;
      font-size: 0.9rem;
    }

    .contact-card label {
      font-size: 0.8rem;
      font-weight: 500;
    }

    .contact-card input,
    .contact-card textarea,
    .contact-card select {
      width: 100%;
      padding: 0.55rem 0.7rem;
      border-radius: 0.6rem;
      border: 1px solid rgba(0,0,0,0.15);
      font: inherit;
    }

    .contact-card textarea {
      min-height: 90px;
      resize: vertical;
    }

    .contact-info {
      font-size: 0.9rem;
      color: var(--muted);
    }

    .contact-info p {
      margin-bottom: 0.35rem;
    }

    footer {
      border-top: 1px solid rgba(0,0,0,0.06);
      padding: 1rem 1.25rem 1.5rem;
      font-size: 0.8rem;
      color: var(--muted);
    }

    .footer-inner {
      max-width: 1100px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
      align-items: center;
    }

    @media (max-width: 820px) {
      .hero { grid-template-columns: minmax(0,1fr); }
      .hero-image { order: -1; }
      .cards-grid { grid-template-columns: minmax(0, 1fr); }
      .process-steps { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .gallery { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .two-column { grid-template-columns: minmax(0, 1fr); }
      .nav-links { display: none; }
    }

    @media (max-width: 520px) {
      .process-steps, .gallery { grid-template-columns: minmax(0, 1fr); }
      .hero-actions { flex-direction: column; align-items: stretch; }
    }
  </style>
</head>
<body>

<header>
  <div class="nav">
    <div class="logo">
      <span class="icon">✂️</span>
      <span>Little Bitz Stiches</span>
    </div>
    <div class="nav-links">
      <a href="#services">Services</a>
      <a href="#pricing">Pricing</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </div>
  </div>
</header>

<section class="hero" id="top">
  <div class="hero-text">
    <h1>Custom <span>Embroidery & Sewing</span> with a personal touch.</h1>
    <p>
      From logos on workwear to hems, zippers, and special occasion outfits —
      I help your pieces fit, feel, and look their best.
    </p>
    <div class="hero-badges">
      <span class="hero-badge">✨ Custom Embroidery</span>
      <span class="hero-badge">🧵 Alterations & Repairs</span>
      <span class="hero-badge">🎁 Small-batch gifts</span>
    </div>
    <div class="hero-actions">
      <a href="#contact" class="btn-primary">Request a Quote</a>
      <a href="#pricing" class="btn-outline">View Pricing Guide</a>
    </div>
    <p class="hero-note">Located in Shade Gap, PA – turnaround times vary by project.</p>
  </div>

  <div class="hero-image">
    <div class="mock-card">
      <div class="mock-title">
        <span>Sample Embroidery Order</span>
        <span class="mock-tag">Estimate</span>
      </div>
      <div class="mock-fields">
        <div>
          <div class="mock-label">Customer</div>
          <div class="mock-value">Local Business Logo</div>
        </div>
        <div>
          <div class="mock-label">Garments</div>
          <div class="mock-value">6 Polo Shirts</div>
        </div>
        <div>
          <div class="mock-label">Stitch Count</div>
          <div class="mock-value">9,500 / shirt</div>
        </div>
        <div>
          <div class="mock-label">Hoop Size</div>
          <div class="mock-value">5x7</div>
        </div>
      </div>
      <div class="mock-price">
        <div>
          <div class="mock-label">Includes</div>
          <div class="mock-value">Digitizing · Thread · Stabilizer</div>
        </div>
        <div>
          <span class="amount">$17 / shirt</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="services">
  <div class="section-inner">
    <h2 class="section-title">Services</h2>
    <p class="section-sub">
      Whether you need a simple repair or a fully custom design, I offer flexible options for
      individuals, families, and small businesses.
    </p>

    <div class="cards-grid">
      <div class="card">
        <span class="pill">Embroidery</span>
        <h3>Logos & Monograms</h3>
        <p>
          Perfect for workwear, spirit wear, baby gifts, and keepsakes. I can embroider names,
          monograms, and custom designs on shirts, jackets, bags, and more.
        </p>
        <p class="price-line"><strong>Popular items:</strong> polos, hoodies, hats, totes, towels.</p>
      </div>

      <div class="card">
        <span class="pill">Alterations</span>
        <h3>Hems, Zippers & Resizing</h3>
        <p>
          From too-long pants to broken zippers and small fit adjustments, I help your clothes
          feel comfortable and polished.
        </p>
        <p class="price-line"><strong>Examples:</strong> pant hems, dress straps, zipper replacement.</p>
      </div>

      <div class="card">
        <span class="pill">Custom Sewing</span>
        <h3>Simple Custom Projects</h3>
        <p>
          Small-batch items like pillows, simple skirts, scrunchies, and basic home décor pieces.
          Great for gifts or personal use.
        </p>
        <p class="price-line"><strong>Ask about:</strong> themed sets, matching accessories, and more.</p>
      </div>
    </div>
  </div>
</section>

<section id="pricing">
  <div class="section-inner">
    <h2 class="section-title">Pricing Guide</h2>
    <p class="section-sub">
      Exact pricing depends on the design, fabric, and complexity. These ranges give you a general idea.
      I’ll always confirm your total before starting.
    </p>

    <div class="two-column">
      <div class="card">
        <h3>Embroidery</h3>
        <p class="price-line"><strong>Basic name/monogram:</strong> from $8</p>
        <p class="price-line"><strong>Small chest logo (up to ~7k stitches):</strong> $12–$18</p>
        <p class="price-line"><strong>Larger designs / back pieces:</strong> starting at $25</p>
        <p class="price-line"><strong>Hats & specialty items:</strong> quote based on item & design</p>
        <p style="margin-top:0.5rem; font-size:0.85rem; color:var(--muted);">
          Rush options may be available for an additional fee. Customer-provided items are welcome
          but done at your own risk.
        </p>
      </div>

      <div class="card">
        <h3>Alterations & Sewing</h3>
        <p class="price-line"><strong>Pant hems:</strong> from $12</p>
        <p class="price-line"><strong>Dress/Skirt hems:</strong> from $18</p>
        <p class="price-line"><strong>Zipper replacement:</strong> from $18 (plus zipper if provided)</p>
        <p class="price-line"><strong>Simple repairs (buttons, small tears):</strong> from $5</p>
        <p style="margin-top:0.5rem; font-size:0.85rem; color:var(--muted);">
          Final price depends on fabric type, lining, and how much work is needed. I’ll walk
          through options with you.
        </p>
      </div>
    </div>

    <div style="margin-top:1.25rem;">
      <h3 style="font-size:1rem; margin-bottom:0.4rem;">How it works</h3>
      <div class="process-steps">
        <div class="step">
          <div class="step-number">1</div>
          <div><strong>Send your idea</strong></div>
          <div>Describe your project, attach any logos or inspiration photos, and share your deadline.</div>
        </div>
        <div class="step">
          <div class="step-number">2</div>
          <div><strong>Get a quote</strong></div>
          <div>I’ll confirm pricing, timing, and any details I need before we begin.</div>
        </div>
        <div class="step">
          <div class="step-number">3</div>
          <div><strong>Drop off or ship</strong></div>
          <div>We’ll coordinate local drop-off / pickup or discuss shipping if needed.</div>
        </div>
        <div class="step">
          <div class="step-number">4</div>
          <div><strong>Pickup & enjoy</strong></div>
          <div>Try on, check the fit/design, and take your refreshed or customized item home.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="gallery">
  <div class="section-inner">
    <h2 class="section-title">Project Gallery</h2>
    <p class="section-sub">
      A few ideas of what we can do together. Replace these boxes with your own photos when you’re ready.
    </p>
    <div class="gallery">
      <div class="gallery-item">Add photo: logo on polos</div>
      <div class="gallery-item">Add photo: monogrammed towels</div>
      <div class="gallery-item">Add photo: hemmed pants</div>
      <div class="gallery-item">Add photo: zipper repair</div>
      <div class="gallery-item">Add photo: baby blanket embroidery</div>
      <div class="gallery-item">Add photo: custom gift set</div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="section-inner">
    <h2 class="section-title">Request a Quote</h2>
    <p class="section-sub">
      Share a few details so I can give you an accurate estimate. I usually respond within 1–2 business days.
    </p>

    <div class="two-column">
      <div class="contact-card">
        <!-- Contact form sends to your email -->
        <form action="mailto:littlebitzstiches@gmail.com" method="post" enctype="text/plain">
          <div>
            <label for="name">Name</label>
            <input id="name" name="Name" type="text" placeholder="Your name" required />
          </div>
          <div>
            <label for="email">Email</label>
            <input id="email" name="Email" type="email" placeholder="you@example.com" required />
          </div>
          <div>
            <label for="service">Service type</label>
            <select id="service" name="Service">
              <option value="Embroidery">Embroidery</option>
              <option value="Alterations">Alterations</option>
              <option value="Custom Sewing">Custom Sewing</option>
              <option value="Other">Other / Not sure</option>
            </select>
          </div>
          <div>
            <label for="details">Project details</label>
            <textarea id="details" name="Details" placeholder="Tell me about your item(s), colors, design, deadline, etc."></textarea>
          </div>
          <div>
            <label for="deadline">Ideal date needed</label>
            <input id="deadline" name="Deadline" type="text" placeholder="Example: March 15, 2026" />
          </div>
          <button class="btn-primary" type="submit">Send Request</button>
        </form>
      </div>

      <div class="contact-info">
        <p><strong>Little Bitz Stiches</strong></p>
        <p>Shade Gap, PA</p>
        <p>Email: <a href="mailto:littlebitzstiches@gmail.com">littlebitzstiches@gmail.com</a></p>
        <p>Instagram: <a href="#">@littlebitzstiches</a></p>
        <p style="margin-top:0.75rem;">
          If you’re local, we’ll schedule a drop-off or fitting time. For certain projects, shipping may be possible.
        </p>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="footer-inner">
    <span>© <span id="year"></span> Little Bitz Stiches. All rights reserved.</span>
    <span>Custom embroidery & sewing services.</span>
  </div>
</footer>

<script>
  document.getElementById("year").textContent = new Date().getFullYear();
</script>

</body>
</html>
