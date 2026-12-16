<html lang="en">
<head>
    <style>
        :root {
            --glass-bg: rgba(13, 17, 23, 0.98);
            --glass-border: rgba(88, 166, 255, 0.4);
            --accent-glow: #58a6ff;
        }

        /* 1. TOP-CENTER OVERLAY */
        #promo-banner {
            position: fixed;
            top: 20px; /* Positioned at top */
            left: 50%;
            transform: translate(-50%, -150%); /* Hidden above screen */
            opacity: 0;
            visibility: hidden;
            
            width: 90%;
            max-width: 360px;
            background: var(--glass-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            padding: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.6);
            z-index: 10000;
            transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.1);
            cursor: pointer;
        }

        #promo-banner.active {
            transform: translate(-50%, 0); /* Slides down into view */
            opacity: 1;
            visibility: visible;
        }

        /* 2. SLIDE CONTENT WITH THUMBNAILS */
        .slide-container {
            position: relative;
            height: 70px;
            overflow: hidden;
        }

        .slide {
            position: absolute;
            width: 100%;
            display: flex; /* Flex for Image + Text */
            align-items: center;
            gap: 15px;
            opacity: 0;
            transform: translateX(20px);
            transition: all 0.5s ease;
        }

        .slide.current {
            opacity: 1;
            transform: translateX(0);
        }

        .thumb {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            object-fit: cover;
            border: 1px solid var(--glass-border);
        }

        .text-content {
            text-align: left;
            flex: 1;
        }

        #promo-banner p {
            margin: 0;
            font-size: 0.85rem;
            color: #ffffff;
            line-height: 1.3;
        }

        .highlight { color: var(--accent-glow); font-weight: 700; }

        .badge {
            background: var(--accent-glow);
            color: #000;
            font-size: 0.6rem;
            padding: 1px 8px;
            border-radius: 4px;
            font-weight: 800;
            text-transform: uppercase;
            margin-bottom: 4px;
            display: inline-block;
        }

        /* 3. TOP-RIGHT FLOATING LAUNCHER */
        #floating-trigger {
            position: fixed;
            right: 20px;
            top: 30px; /* Positioned at top */
            width: 50px;
            height: 50px;
            background: var(--accent-glow);
            border-radius: 15px;
            display: none;
            align-items: center;
            justify-content: center;
            color: #0d1117;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(88, 166, 255, 0.4);
            z-index: 9997;
            animation: pulse-top 2s infinite;
        }

        @keyframes pulse-top {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        /* 4. UTILS */
        .close-btn {
            position: absolute;
            bottom: -35px; /* Moved close button below for top-banner UX */
            left: 50%;
            transform: translateX(-50%);
            background: rgba(255,255,255,0.1);
            color: white;
            border: 1px solid rgba(255,255,255,0.2);
            border-radius: 20px;
            padding: 4px 15px;
            font-size: 0.7rem;
            cursor: pointer;
            backdrop-filter: blur(5px);
        }

        #progress-bar {
            position: absolute;
            top: 0;
            left: 0;
            height: 3px;
            background: var(--accent-glow);
            width: 0%;
            transition: width 3s linear;
            border-radius: 20px 20px 0 0;
        }
    </style>
</head>
<body>

    <div id="promo-banner">
        <div id="progress-bar"></div>
        
        <div class="slide-container">
            <div class="slide current" data-link="https://debeatzgh1.github.io/Home-/">
                <img src="https://picsum.photos/100?random=1" class="thumb" alt="icon">
                <div class="text-content">
                    <span class="badge">Ecosystem</span>
                    <p>Your sleek <span class="highlight">lifestyle hub</span> is ready.</p>
                </div>
            </div>
            <div class="slide" data-link="https://t.me/Miningstoncoin99_bot">
                <img src="https://picsum.photos/100?random=2" class="thumb" alt="icon">
                <div class="text-content">
                    <span class="badge">Mining</span>
                    <p>Verified <span class="highlight">Crypto Bots</span> active now.</p>
                </div>
            </div>
            <div class="slide" data-link="https://mybrandsonline.blogspot.com/">
                <img src="https://picsum.photos/100?random=3" class="thumb" alt="icon">
                <div class="text-content">
                    <span class="badge">Insights</span>
                    <p>Latest <span class="highlight">Brand News</span> and updates.</p>
                </div>
            </div>
        </div>

        <button class="close-btn" onclick="closeBanner(event)">Dismiss</button>
    </div>

    <div id="floating-trigger" onclick="showBannerSequence()">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M18 15l-6-6-6 6"/></svg>
    </div>

    <script>
        const banner = document.getElementById('promo-banner');
        const fab = document.getElementById('floating-trigger');
        const slides = document.querySelectorAll('.slide');
        const progress = document.getElementById('progress-bar');
        
        let currentSlide = 0;
        let slideInterval;

        banner.onclick = () => {
            window.open(slides[currentSlide].getAttribute('data-link'), '_blank');
        };

        function resetProgress() {
            progress.style.transition = 'none';
            progress.style.width = '0%';
            setTimeout(() => {
                progress.style.transition = 'width 3s linear';
                progress.style.width = '100%';
            }, 50);
        }

        function startAutoSlide() {
            resetProgress();
            slideInterval = setInterval(() => {
                slides[currentSlide].classList.remove('current');
                currentSlide = (currentSlide + 1) % slides.length;
                slides[currentSlide].classList.add('current');
                resetProgress();
            }, 3000);
        }

        function showBannerSequence() {
            fab.style.display = 'none';
            banner.classList.add('active');
            startAutoSlide();
        }

        function closeBanner(event) {
            event.stopPropagation(); 
            banner.classList.remove('active');
            fab.style.display = 'flex';
            clearInterval(slideInterval);
        }

        window.onload = () => setTimeout(showBannerSequence, 1000);
    </script>
</body>
</html>



<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>productivity Tools FAQ Hub</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  font-family:'Poppins',sans-serif;
  background:#07111f;
  color:#fff;
  overflow-x:hidden;
}

/* HERO */
.hero{
  padding:70px 20px 50px;
  text-align:center;
  background:
  linear-gradient(rgba(4,9,20,.8),rgba(4,9,20,.9)),
  url('https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?q=80&w=1200&auto=format&fit=crop') center/cover;
}

.hero h1{
  font-size:2.4rem;
  line-height:1.2;
  margin-bottom:18px;
}

.hero p{
  max-width:900px;
  margin:auto;
  color:#d7d7d7;
  line-height:1.8;
}

.hero-btns{
  margin-top:28px;
  display:flex;
  gap:15px;
  justify-content:center;
  flex-wrap:wrap;
}

.hero-btns a{
  text-decoration:none;
  padding:14px 22px;
  border-radius:50px;
  font-weight:600;
  transition:.3s;
}

.btn-primary{
  background:#00d4ff;
  color:#07111f;
}

.btn-secondary{
  border:1px solid #00d4ff;
  color:#00d4ff;
}

.hero-btns a:hover{
  transform:translateY(-4px);
}

/* SEARCH */
.search-wrap{
  padding:25px 20px;
  max-width:1100px;
  margin:auto;
}

.search-box{
  width:100%;
  padding:16px 20px;
  border:none;
  border-radius:18px;
  background:#111d2f;
  color:#fff;
  font-size:1rem;
  outline:none;
}

/* FAQ */
.container{
  max-width:1100px;
  margin:auto;
  padding:20px;
}

.section-title{
  font-size:1.6rem;
  margin-bottom:20px;
  color:#00d4ff;
}

.faq{
  display:grid;
  gap:18px;
}

.faq-item{
  background:#101a2c;
  border-radius:18px;
  overflow:hidden;
  border:1px solid rgba(255,255,255,.05);
  transition:.3s;
}

.faq-item:hover{
  transform:translateY(-4px);
}

.faq-question{
  width:100%;
  background:none;
  border:none;
  color:#fff;
  padding:22px;
  text-align:left;
  font-size:1rem;
  font-weight:600;
  cursor:pointer;
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.faq-question span{
  color:#00d4ff;
  font-size:1.4rem;
}

.faq-answer{
  max-height:0;
  overflow:hidden;
  transition:max-height .4s ease;
  padding:0 22px;
}

.faq-answer-content{
  padding-bottom:22px;
  color:#d7d7d7;
  line-height:1.9;
}

.faq-answer ul{
  margin-top:10px;
  padding-left:20px;
}

.faq-answer li{
  margin-bottom:12px;
}

/* TOOL CARDS */
.tool-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:18px;
  margin-top:30px;
}

.tool-card{
  background:#101a2c;
  padding:22px;
  border-radius:18px;
  border:1px solid rgba(255,255,255,.06);
  transition:.3s;
}

.tool-card:hover{
  transform:translateY(-6px);
}

.tool-card h3{
  margin-bottom:10px;
  color:#00d4ff;
}

.tool-card p{
  color:#d5d5d5;
  line-height:1.7;
  font-size:.95rem;
}

/* CTA */
.cta{
  margin:70px 20px;
  padding:40px 25px;
  border-radius:24px;
  background:linear-gradient(135deg,#00d4ff,#3a47d5);
  text-align:center;
}

.cta h2{
  margin-bottom:15px;
  color:#fff;
}

.cta p{
  max-width:900px;
  margin:auto;
  line-height:1.8;
}

.cta a{
  margin-top:22px;
  display:inline-block;
  background:#fff;
  color:#111;
  padding:14px 22px;
  border-radius:50px;
  text-decoration:none;
  font-weight:600;
}

/* FOOTER */
footer{
  text-align:center;
  padding:30px 20px;
  color:#a7a7a7;
}

/* LAZY LOAD */
.lazy-section{
  opacity:0;
  transform:translateY(40px);
  transition:1s;
}

.lazy-section.show{
  opacity:1;
  transform:translateY(0);
}

/* MOBILE */
@media(max-width:768px){

.hero h1{
  font-size:1.8rem;
}

.section-title{
  font-size:1.3rem;
}

}
</style>
</head>

<body>

<!-- HERO -->
<section class="hero">
  <h1>Best Business Tools & Productivity Resources</h1>

  <p>
    Discover powerful business tools, productivity apps, collaboration platforms,
    marketing solutions, HR systems, AI tools, automation resources, and startup ideas
    designed to help businesses grow faster and improve customer experience.
  </p>

  <div class="hero-btns">
    <a href="#faq" class="btn-primary">Browse Tools</a>
    <a href="#startup" class="btn-secondary">Get Started</a>
  </div>
</section>

<!-- SEARCH -->
<div class="search-wrap">
  <input type="text" id="searchInput" class="search-box"
  placeholder="Search FAQ, tools, startups, CRM, productivity..." />
</div>

<!-- FAQ -->
<div class="container">

  <h2 class="section-title">Frequently Asked Questions</h2>

  <div class="faq" id="faq">

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        What are productivity tools?
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">
          Productivity tools are software applications designed to help individuals and teams organise tasks, manage time, and increase efficiency in work or personal life.

          <br><br>

          These apps streamline workflows, improve collaboration, optimise resource usage, and enhance customer service experiences for startups and businesses.
        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        Best Task Management Tools
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          <ul>
            <li><strong>Todoist</strong> — Organise tasks and priorities efficiently.</li>
            <li><strong>Trello</strong> — Visual project boards and workflow tracking.</li>
            <li><strong>Asana</strong> — Team collaboration and project management.</li>
            <li><strong>Notion</strong> — Workspace for notes, tasks, and databases.</li>
            <li><strong>Monday.com</strong> — Workflow automation and project planning.</li>
          </ul>

        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        Best Communication & Collaboration Tools
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          <ul>
            <li><strong>Slack</strong> — Real-time team messaging.</li>
            <li><strong>Microsoft Teams</strong> — Meetings and workplace collaboration.</li>
            <li><strong>Zoom</strong> — Video conferencing and webinars.</li>
            <li><strong>Google Workspace</strong> — Docs, Drive, Meet, and productivity tools.</li>
            <li><strong>Discord</strong> — Community and business communication platform.</li>
          </ul>

        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        Best Marketing & Sales Tools
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          <ul>
            <li><strong>HubSpot</strong> — CRM and marketing automation.</li>
            <li><strong>Salesforce</strong> — Enterprise customer management system.</li>
            <li><strong>MailChimp</strong> — Email marketing campaigns.</li>
            <li><strong>SEMrush</strong> — SEO and keyword optimisation.</li>
            <li><strong>Hootsuite</strong> — Social media scheduling and analytics.</li>
          </ul>

        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        Accounting & Financial Tools
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          <ul>
            <li><strong>QuickBooks</strong> — Business accounting software.</li>
            <li><strong>Xero</strong> — Cloud accounting and bookkeeping.</li>
            <li><strong>FreshBooks</strong> — Invoicing and expense tracking.</li>
            <li><strong>Expensify</strong> — Expense management platform.</li>
            <li><strong>Harvest</strong> — Time tracking and invoicing.</li>
          </ul>

        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        HR & Employee Management Tools
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          <ul>
            <li><strong>BambooHR</strong> — Employee onboarding and HR.</li>
            <li><strong>Workday</strong> — HR and workforce management.</li>
            <li><strong>Greenhouse</strong> — Recruitment management.</li>
            <li><strong>15Five</strong> — Performance reviews and feedback.</li>
            <li><strong>Zenefits</strong> — HR automation and benefits.</li>
          </ul>

        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        Data Analysis & Visualisation Tools
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          <ul>
            <li><strong>Power BI</strong> — Business intelligence dashboards.</li>
            <li><strong>Tableau</strong> — Interactive visual analytics.</li>
            <li><strong>Google Data Studio</strong> — Free reporting dashboards.</li>
            <li><strong>Excel</strong> — Spreadsheet analysis and calculations.</li>
            <li><strong>Plotly</strong> — Interactive chart creation.</li>
          </ul>

        </div>
      </div>
    </div>

    <!-- ITEM -->
    <div class="faq-item lazy-section">
      <button class="faq-question">
        AI Startup Ideas & Automation
        <span>+</span>
      </button>

      <div class="faq-answer">
        <div class="faq-answer-content">

          Tired of cookie-cutter startups? Build your own empire with AI tools and automation.

          <br><br>

          Create:
          <ul>
            <li>AI-powered eCommerce websites</li>
            <li>Android and Web Apps</li>
            <li>Customer service chatbots</li>
            <li>AI business assistants</li>
            <li>Automated marketing systems</li>
          </ul>

          You no longer need advanced coding skills to launch powerful online businesses.
        </div>
      </div>
    </div>

  </div>

  <!-- TOOL CARDS -->
  <div class="tool-grid lazy-section">

    <div class="tool-card">
      <h3>Hosting & Domains</h3>
      <p>
        Domain registration, cloud hosting, VPS servers,
        WordPress hosting, and website deployment tools.
      </p>
    </div>

    <div class="tool-card">
      <h3>E-commerce Tools</h3>
      <p>
        Astra, Ecwid, Take App, and dropshipping solutions
        for launching online stores quickly.
      </p>
    </div>

    <div class="tool-card">
      <h3>Affiliate Platforms</h3>
      <p>
        Adsterra, Spocket, Fiverr affiliate tools,
        CPM management, and monetisation systems.
      </p>
    </div>

    <div class="tool-card">
      <h3>Customer Service</h3>
      <p>
        LiveChat, WhatsApp commerce, CRM systems,
        and customer engagement widgets.
      </p>
    </div>

    <div class="tool-card">
      <h3>Creative Tools</h3>
      <p>
        Canva, Stylesi AI, Elfsight, and modern
        design platforms for business branding.
      </p>
    </div>

    <div class="tool-card">
      <h3>Business Forms & CRM</h3>
      <p>
        Jotform CRM, Viquote Canvas,
        automation forms, and workflow systems.
      </p>
    </div>

  </div>

</div>

<!-- CTA -->
<section class="cta lazy-section" id="startup">

  <h2>Build Your Startup With AI</h2>

  <p>
    AI is transforming businesses worldwide. Launch smarter startups,
    automate customer service, improve productivity, and create scalable
    digital products with powerful business tools and automation systems.
  </p>

  <a href="#">Browse Tools & Resources</a>

</section>

<!-- FOOTER -->
<footer>
  © 2026 Business Tools Hub • Productivity • AI • Startups • Automation
</footer>

<script>/* FAQ TOGGLE */
document.querySelectorAll(".faq-question").forEach(btn => {

  btn.addEventListener("click", () => {

    const answer = btn.nextElementSibling;
    const icon = btn.querySelector("span");

    if(answer.style.maxHeight){
      answer.style.maxHeight = null;
      icon.textContent = "+";
    } else {
      answer.style.maxHeight = answer.scrollHeight + "px";
      icon.textContent = "−";
    }

  });

});

/* SEARCH FILTER */
const searchInput = document.getElementById("searchInput");

searchInput.addEventListener("keyup", function(){

  const filter = this.value.toLowerCase();
  const items = document.querySelectorAll(".faq-item");

  items.forEach(item => {

    const text = item.innerText.toLowerCase();

    if(text.includes(filter)){
      item.style.display = "block";
    } else {
      item.style.display = "none";
    }

  });

});

/* LAZY LOAD ANIMATION */
const lazySections = document.querySelectorAll(".lazy-section");

const observer = new IntersectionObserver(entries => {

  entries.forEach(entry => {

    if(entry.isIntersecting){
      entry.target.classList.add("show");
    }

  });

}, {
  threshold:0.1
});

lazySections.forEach(section => {
  observer.observe(section);
});

</script>

</body>
</html>





<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Digital Products Catalog</title>
<style>
  body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: #f5f5f5;
    margin: 0;
    padding: 20px;
  }

  h2 {
    text-align: center;
    color: #16a34a;
    margin-bottom: 20px;
  }

  .carousel {
    display: flex;
    overflow-x: auto;
    scroll-behavior: smooth;
    gap: 20px;
    padding-bottom: 10px;
  }

  .carousel::-webkit-scrollbar {
    height: 8px;
  }

  .carousel::-webkit-scrollbar-thumb {
    background: #16a34a;
    border-radius: 4px;
  }

  .product-card {
    background: #fff;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    min-width: 250px;
    flex: 0 0 auto;
    padding: 15px;
    transition: transform 0.3s;
  }

  .product-card:hover {
    transform: translateY(-5px);
  }

  .product-card img {
    width: 100%;
    border-radius: 10px;
    object-fit: cover;
    height: 140px;
  }

  .product-title {
    font-size: 16px;
    font-weight: bold;
    margin: 10px 0 5px;
    color: #111;
  }

  .product-desc {
    font-size: 14px;
    color: #555;
    margin-bottom: 10px;
  }

  .product-btn {
    display: inline-block;
    padding: 8px 14px;
    background: #16a34a;
    color: #fff;
    text-decoration: none;
    border-radius: 6px;
    font-weight: bold;
    transition: background 0.3s;
    cursor: pointer;
  }

  .product-btn:hover {
    background: #13803d;
  }

  /* Fullscreen iframe overlay */
  #iframeOverlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.85);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 999;
  }

  #iframeOverlay iframe {
    width: 90%;
    height: 90%;
    border: none;
    border-radius: 10px;
    box-shadow: 0 0 20px rgba(0,0,0,0.5);
  }

  #iframeOverlay .close-btn {
    position: absolute;
    top: 20px;
    right: 30px;
    font-size: 28px;
    color: #fff;
    cursor: pointer;
    font-weight: bold;
  }
</style>
</head>
<body>

<h2>Digital Products Catalog</h2>

<div class="carousel">
  <!-- Product Cards -->
  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Appgeyser" alt="Appgeyser">
    <div class="product-title">Appgeyser</div>
    <div class="product-desc">Create mobile apps quickly without coding.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967486121')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Beehive" alt="Beehive">
    <div class="product-title">Beehive</div>
    <div class="product-desc">Manage your business workflow efficiently.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967483111')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Adkeep" alt="Adkeep">
    <div class="product-title">Adkeep</div>
    <div class="product-desc">Track and optimize your ad campaigns easily.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967348012')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Fiverr" alt="Fiverr">
    <div class="product-title">Fiverr</div>
    <div class="product-desc">Hire freelancers for any task or project.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967513178')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Appcreator24" alt="Appcreator24">
    <div class="product-title">Appcreator24</div>
    <div class="product-desc">Build apps quickly and publish to stores.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967511028')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Alibaba" alt="Alibaba">
    <div class="product-title">Alibaba</div>
    <div class="product-desc">Find suppliers and source products globally.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967509414')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Help+Desk" alt="Help Desk">
    <div class="product-title">Help Desk</div>
    <div class="product-desc">Provide customer support with ease.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967506031')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Takeapp" alt="Takeapp">
    <div class="product-title">Takeapp</div>
    <div class="product-desc">Create and manage mobile apps effortlessly.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967505306')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Adsterra" alt="Adsterra">
    <div class="product-title">Adsterra</div>
    <div class="product-desc">Monetize your website traffic effectively.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967503347')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Ecwid" alt="Ecwid">
    <div class="product-title">Ecwid</div>
    <div class="product-desc">Turn any website into an online store.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967502392')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Logo+Maker" alt="Logo Maker">
    <div class="product-title">Logo Maker</div>
    <div class="product-desc">Design professional logos in minutes.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967500184')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Yazing" alt="Yazing">
    <div class="product-title">Yazing</div>
    <div class="product-desc">Affiliate marketing made simple and profitable.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967499210')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Elfsight" alt="Elfsight">
    <div class="product-title">Elfsight</div>
    <div class="product-desc">Add widgets and integrations to your website.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967498283')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Technoant" alt="Technoant">
    <div class="product-title">Technoant</div>
    <div class="product-desc">Create professional apps for Android and iOS.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967496836')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Website+Coin" alt="Website Coin">
    <div class="product-title">Website Coin</div>
    <div class="product-desc">Monetize websites and earn digital currency.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967494603')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Discount" alt="Discount">
    <div class="product-title">Discount</div>
    <div class="product-desc">Get the best deals and coupon offers online.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967491004')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Hosterbox" alt="Hosterbox">
    <div class="product-title">Hosterbox</div>
    <div class="product-desc">Reliable web hosting services for all needs.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967488810')">View</a>
  </div>

  <div class="product-card">
    <img src="https://via.placeholder.com/300x140?text=Stylsi+AI" alt="Stylsi AI">
    <div class="product-title">Stylsi AI</div>
    <div class="product-desc">AI-powered tool for creative content generation.</div>
    <a class="product-btn" onclick="openLink('https://gitlab.com/debeatz4/Digital-creators-hub/-/wikis/home#note_2967487653')">View</a>
  </div>
</div>

<!-- Fullscreen iframe overlay -->
<div id="iframeOverlay">
  <span class="close-btn" onclick="closeIframe()">×</span>
  <iframe id="productIframe" src=""></iframe>
</div>

<script>
  function openLink(url) {
    // List of Blogger domains to open in iframe
    const bloggerDomains = ['blogspot', 'wordpress', 'tumblr'];

    const isBlogger = bloggerDomains.some(domain => url.includes(domain));
    if(isBlogger) {
      document.getElementById('productIframe').src = url;
      document.getElementById('iframeOverlay').style.display = 'flex';
    } else {
      window.open(url, '_blank');
    }
  }

  function closeIframe() {
    const iframe = document.getElementById('productIframe');
    iframe.src = '';
    document.getElementById('iframeOverlay').style.display = 'none';
  }
</script>

</body>
</html>






<style>
        :root {
            --glass-bg: rgba(255, 255, 255, 0.1);
            --glass-border: rgba(255, 255, 255, 0.2);
            --accent-blue: #3b82f6;
            --accent-red: #e11d48;
            --accent-green: #10b981;
        }

        body { margin: 0; background: #0f172a; font-family: 'Segoe UI', sans-serif; }

        /* Floating Launcher - Left Middle */
        #floating-launcher {
            position: fixed;
            left: 0;
            top: 50%;
            transform: translateY(-50%);
            z-index: 10001;
            display: flex;
            flex-direction: column;
            gap: 12px;
            background: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(12px);
            padding: 15px 10px;
            border-radius: 0 20px 20px 0;
            border: 1px solid var(--glass-border);
            border-left: none;
            box-shadow: 5px 0 20px rgba(0,0,0,0.4);
        }

        .nav-icon {
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            color: white;
            font-size: 1.3rem;
            border-radius: 12px;
            transition: all 0.3s ease;
            background: var(--glass-bg);
        }

        .nav-icon:hover {
            background: var(--accent-blue);
            transform: translateX(5px);
        }

        .pulse { animation: heartbeat 1.5s infinite; }
        @keyframes heartbeat {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* Overlay Styling */
        #overlay-container {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            z-index: 10002;
            background: #000;
        }

        .overlay-header {
            position: absolute;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10003;
            display: flex;
            gap: 20px;
            width: 900%;
            justify-content: center;
        }

        .btn-ctrl {
            padding: 10px 18px;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border: 1px solid var(--glass-border);
            color: white;
            border-radius: 30px;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 400;
            transition: 0.3s;
        }

        .btn-ctrl:hover { background: var(--accent-blue); }
        .btn-close:hover { background: var(--accent-red); }
        .btn-auth { background: rgba(59, 130, 246, 0.2); border-color: var(--accent-blue); }
        .btn-auth.disabled { background: var(--accent-green); cursor: default; }

        iframe { width: 100%; height: 100%; border: none; }
    </style>



    <div id="floating-launcher">
        <div class="nav-icon pulse" onclick="toggleOverlay()" title="Open">❯</div>
        <div class="nav-icon" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">↑</div>
        <div class="nav-icon" onclick="window.scrollTo({top: document.body.scrollHeight, behavior: 'smooth'})">↓</div>
    </div>

    <div id="overlay-container">
        <div class="overlay-header">
            <button class="btn-ctrl btn-close" onclick="toggleOverlay()"> [X]</button>
            <button id="auth-btn" class="btn-ctrl btn-auth" onclick="handleAuth()">Sign in </button>
            <button class="btn-ctrl" onclick="toggleFullScreen()"> ⛶</button>
        </div>
        <iframe id="main-frame" src="https://c8b5bd3d12c145319f1fe354d2c51f79.elf.site"></iframe>
    </div>

<script>
    const overlay = document.getElementById('overlay-container');
    const authBtn = document.getElementById('auth-btn');
    let autoPopupInterval;

    function toggleOverlay() {
        overlay.style.display = (overlay.style.display === 'block') ? 'none' : 'block';
    }

    function toggleFullScreen() {
        if (!document.fullscreenElement) {
            overlay.requestFullscreen();
        } else {
            document.exitFullscreen();
        }
    }

    function runAutoPopup() {
        // Skip if user came from the target URL
        if (document.referrer.includes("debeatzgh1.github.io/firebase-front-end-components")) {
            console.log("Referrer match - Auto-popup suppressed.");
            return;
        }

        if (overlay.style.display !== 'block') {
            toggleOverlay();
        }
    }

    function handleAuth() {
        // Stop the loop
        clearInterval(autoPopupInterval);
        
        // Update Button Style
        authBtn.innerText = "Deactivated ";
        authBtn.classList.add('disabled');
        authBtn.onclick = null; // Disable further clicks
        
        console.log("User 'Authenticated' - Loop stopped.");
    }

    // Start the 5-second loop
    autoPopupInterval = setInterval(runAutoPopup, 6000);

    // Initial trigger
    window.onload = () => setTimeout(runAutoPopup, 1000);
</script>



<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#0f172a">
<meta name="description" content="Tech and AI Digital Hub — business tools, AI resources, productivity guides and digital products.">
<title>AI | Digital Hub</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#08111f;--panel:#101c30;--panel2:#14233a;--line:rgba(255,255,255,.09);--text:#f5f8ff;--muted:#aab8cc;--blue:#2563eb;--green:#10b981;--gold:#f59e0b;--pink:#d946ef;--radius:22px;--shadow:0 18px 55px rgba(0,0,0,.28)}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:90px}body{margin:0;background:radial-gradient(ellipse at 15% 0%,rgba(37,99,235,.16),transparent 36%),var(--bg);color:var(--text);font-family:Inter,system-ui,sans-serif;line-height:1.65}a{color:inherit;text-decoration:none}button,input{font:inherit}button,a{-webkit-tap-highlight-color:transparent}.wrap{width:min(1160px,calc(100% - 36px));margin:auto}.topbar{position:sticky;top:0;z-index:20;background:rgba(8,17,31,.88);backdrop-filter:blur(18px);border-bottom:1px solid var(--line)}.nav{height:72px;display:flex;align-items:center;justify-content:space-between;gap:18px}.brand{display:flex;align-items:center;gap:11px;font-weight:800;letter-spacing:-.4px}.brand-mark{width:40px;height:40px;border-radius:13px;display:grid;place-items:center;background:linear-gradient(135deg,var(--blue),var(--green));box-shadow:0 8px 25px #2563eb55}.brand-mark span{font-size:17px}.navlinks{display:flex;align-items:center;gap:22px;color:var(--muted);font-size:13px;font-weight:600}.navlinks a:hover{color:white}.nav-cta,.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:11px 17px;border-radius:13px;background:var(--blue);color:white;font-size:13px;font-weight:700;border:1px solid transparent;cursor:pointer;transition:.2s}.btn:hover,.nav-cta:hover{transform:translateY(-2px);filter:brightness(1.1)}.btn.secondary{background:rgba(255,255,255,.04);border-color:var(--line);color:var(--text)}.btn.green{background:var(--green);color:#04130e}.hero{padding:82px 0 62px;position:relative;overflow:hidden}.hero:after{content:"";position:absolute;width:360px;height:360px;border-radius:50%;background:#2563eb20;filter:blur(65px);right:-100px;top:10px;pointer-events:none}.eyebrow{display:inline-flex;align-items:center;gap:8px;border:1px solid #10b98155;background:#10b98112;color:#75edc5;padding:7px 12px;border-radius:50px;font-size:11px;font-weight:800;letter-spacing:.8px;text-transform:uppercase}.hero h1{font-size:clamp(36px,6vw,66px);line-height:1.06;letter-spacing:-2.8px;max-width:800px;margin:22px 0 18px}.gradient{background:linear-gradient(90deg,#60a5fa,#34d399,#fbbf24);-webkit-background-clip:text;background-clip:text;color:transparent}.hero p{max-width:700px;color:var(--muted);font-size:16px}.hero-actions{display:flex;flex-wrap:wrap;gap:12px;margin-top:27px}.stats{display:flex;flex-wrap:wrap;gap:28px;margin-top:40px}.stat strong{display:block;font-size:20px}.stat span{color:var(--muted);font-size:11px}.section{padding:54px 0}.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:24px}.kicker{font-size:11px;text-transform:uppercase;letter-spacing:1.5px;color:#60a5fa;font-weight:800}.section h2{font-size:clamp(25px,4vw,36px);letter-spacing:-1.2px;margin:5px 0}.sub{color:var(--muted);font-size:14px;max-width:650px;margin:0}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.card{background:linear-gradient(145deg,rgba(20,35,58,.95),rgba(13,25,43,.95));border:1px solid var(--line);border-radius:var(--radius);padding:23px;box-shadow:var(--shadow);transition:.22s;min-width:0}.card:hover{transform:translateY(-4px);border-color:#60a5fa66}.card-icon{width:44px;height:44px;border-radius:14px;display:grid;place-items:center;background:#2563eb22;font-size:21px;margin-bottom:17px}.card h3{font-size:17px;margin:0 0 8px}.card p{font-size:13px;color:var(--muted);margin:0 0 17px}.card .link{font-size:12px;font-weight:800;color:#7dd3fc}.tag{display:inline-block;border:1px solid var(--line);border-radius:50px;padding:5px 9px;color:#b9c8dc;font-size:10px;margin:0 5px 5px 0}.searchbar{width:100%;max-width:460px;background:#0d1a2d;border:1px solid var(--line);color:white;border-radius:14px;padding:13px 15px;outline:none}.searchbar:focus{border-color:#60a5fa}.faq-list{display:grid;gap:11px}.faq-item{border:1px solid var(--line);background:var(--panel);border-radius:16px;overflow:hidden}.faq-q{width:100%;padding:17px 19px;background:none;color:white;border:0;display:flex;justify-content:space-between;text-align:left;font-weight:700;cursor:pointer}.faq-a{display:none;padding:0 19px 18px;color:var(--muted);font-size:13px}.faq-item.open .faq-a{display:block}.faq-item.open .plus{transform:rotate(45deg)}.plus{color:#60a5fa;font-size:21px;transition:.2s}.blogbox{display:grid;grid-template-columns:1fr auto;gap:18px;align-items:center;background:linear-gradient(120deg,#132c4c,#102b2b);border:1px solid var(--line);border-radius:24px;padding:28px}.blogbox p{color:var(--muted);font-size:13px;margin:6px 0 0}.cta{padding:38px;border-radius:26px;background:linear-gradient(120deg,#1d4ed8,#087f68);display:flex;justify-content:space-between;align-items:center;gap:20px}.cta h2{margin:0;font-size:clamp(24px,4vw,34px)}.cta p{margin:7px 0 0;color:#e1f5ff;font-size:13px}.cta .btn{background:white;color:#10213b;white-space:nowrap}.footer{border-top:1px solid var(--line);padding:30px 0;color:var(--muted);font-size:12px}.footer-inner{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}.float-btn{position:fixed;right:18px;bottom:20px;z-index:25;border:0;border-radius:50px;padding:13px 17px;background:linear-gradient(120deg,var(--blue),var(--green));color:white;font-weight:800;box-shadow:0 12px 35px #0008;cursor:pointer}.modal{position:fixed;inset:0;background:rgba(2,8,18,.82);backdrop-filter:blur(8px);z-index:50;display:none;padding:18px}.modal.show{display:flex}.modal-panel{width:min(1100px,100%);height:min(780px,100%);margin:auto;background:#0d1829;border:1px solid var(--line);border-radius:20px;overflow:hidden;display:flex;flex-direction:column;box-shadow:0 25px 90px #0009}.modal-head{height:58px;display:flex;align-items:center;justify-content:space-between;padding:0 14px 0 19px;border-bottom:1px solid var(--line);gap:10px}.modal-title{font-size:13px;font-weight:800}.modal-actions{display:flex;gap:7px}.iconbtn{background:#1a2a41;color:white;border:1px solid var(--line);border-radius:9px;padding:7px 10px;cursor:pointer;font-size:12px}.frame-wrap{flex:1;min-height:0;background:white}.frame-wrap iframe{width:100%;height:100%;border:0;background:white}.notice{font-size:11px;color:var(--muted);padding:8px 15px;border-top:1px solid var(--line)}.empty{display:none;color:var(--muted);font-size:13px;padding:15px}.reveal{opacity:0;transform:translateY(18px);transition:.55s}.reveal.visible{opacity:1;transform:none}
@media(max-width:800px){.navlinks{display:none}.grid{grid-template-columns:repeat(2,1fr)}.hero{padding:65px 0 45px}.section{padding:40px 0}.blogbox{grid-template-columns:1fr}.cta{align-items:flex-start;flex-direction:column}}
@media(max-width:540px){.wrap{width:min(100% - 26px,1160px)}.nav{height:64px}.hero h1{letter-spacing:-1.7px}.hero p{font-size:14px}.grid{grid-template-columns:1fr}.card{padding:20px}.section-head{align-items:stretch;flex-direction:column}.searchbar{max-width:none}.stats{gap:18px}.cta{padding:25px}.modal{padding:7px}.modal-panel{border-radius:14px}.modal-head{padding:0 8px 0 12px}.modal-actions{gap:4px}.iconbtn{padding:7px 8px}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{scroll-behavior:auto!important;transition:none!important;animation:none!important}.reveal{opacity:1;transform:none}}
</style>
</head>
<body>
<header class="topbar">
 <div class="wrap nav">
  <a class="brand" href="#home"><span class="brand-mark"><span>DBZ</span></span><span>Productivity <span style="color:#60a5fa">Digital Hub</span></span></a>
  <nav class="navlinks" aria-label="Main navigation"><a href="#resources">Resources</a><a href="#tools">Business tools</a><a href="#faq">FAQ</a><a href="#blog">Blog</a></nav>
  <a class="nav-cta" href="#resources">Explore ↗</a>
 </div>
</header>
<main id="home">
<section class="hero">
 <div class="wrap">
  <span class="eyebrow">✦ Learn · Build · Create</span>
  <h1>Make your next digital idea <span class="gradient">happen.</span></h1>
  <p>Explore practical technology resources, AI learning, productivity tools, business guides and digital creator resources — organised in one simple workspace.</p>
  <div class="hero-actions"><a class="btn" href="#resources">Explore resources <span>→</span></a><button class="btn secondary" data-open="tech">Open Tech & AI Hub ↗</button></div>
  <div class="stats"><div class="stat"><strong>AI + Tech</strong><span>Learning resources</span></div><div class="stat"><strong>Business</strong><span>Practical tool guides</span></div><div class="stat"><strong>Creators</strong><span>Digital resources</span></div></div>
 </div>
</section>

<section class="section" id="resources"><div class="wrap">
 <div class="section-head"><div><div class="kicker">Your workspace</div><h2>Explore the ecosystem</h2><p class="sub">Choose a destination to preview it here or open it in a separate tab.</p></div></div>
 <div class="grid">
  <article class="card reveal"><div class="card-icon">🧠</div><h3>Tech & AI Hub</h3><p>Explore technology, AI learning, web development and digital skills resources.</p><span class="tag">AI learning</span><span class="tag">Technology</span><p><button class="btn" data-open="tech">Open workspace →</button></p></article>
  <article class="card reveal"><div class="card-icon">🛍️</div><h3>Digital Creator Shop</h3><p>Browse creator resources and digital products through the SocialCreator storefront.</p><span class="tag">Creator tools</span><span class="tag">Digital resources</span><p><button class="btn" data-open="shop">Preview shop →</button></p></article>
  <article class="card reveal"><div class="card-icon">🌐</div><h3>My Brands Online</h3><p>Visit the blog for online business ideas, digital tools and publishing resources.</p><span class="tag">Blog</span><span class="tag">Online business</span><p><button class="btn" data-open="blog">Read the blog →</button></p></article>
  <article class="card reveal"><div class="card-icon">📚</div><h3>Business & Productivity FAQ</h3><p>Find concise introductions to task management, collaboration, marketing and business systems.</p><span class="tag">Productivity</span><span class="tag">Business basics</span><p><a class="link" href="#faq">Browse questions →</a></p></article>
  <article class="card reveal"><div class="card-icon">💡</div><h3>Startup & Automation Ideas</h3><p>Learn how websites, apps, customer support tools and automation can support a project.</p><span class="tag">Project ideas</span><span class="tag">Automation</span><p><a class="link" href="#tools">Explore categories →</a></p></article>
  <article class="card reveal"><div class="card-icon">🧩</div><h3>Digital Skills</h3><p>Build a foundation in web publishing, content creation, design and responsible use of AI.</p><span class="tag">Web</span><span class="tag">Creative skills</span><p><button class="btn secondary" data-open="tech">Explore learning →</button></p></article>
 </div>
</div></section>

<section class="section" id="tools"><div class="wrap">
 <div class="section-head"><div><div class="kicker">Discover categories</div><h2>Business tools & productivity</h2><p class="sub">A quick guide to common software categories. Availability, pricing and features vary by provider.</p></div><input id="toolSearch" class="searchbar" type="search" placeholder="Filter categories…" aria-label="Filter tool categories"></div>
 <div class="grid" id="toolGrid">
  <article class="card tool-card reveal"><div class="card-icon">✅</div><h3>Task management</h3><p>Organise tasks, plan projects, track progress and coordinate team work.</p><span class="tag">Todoist</span><span class="tag">Trello</span><span class="tag">Asana</span><span class="tag">Notion</span></article>
  <article class="card tool-card reveal"><div class="card-icon">💬</div><h3>Communication</h3><p>Support meetings, messaging, shared documents and team collaboration.</p><span class="tag">Slack</span><span class="tag">Teams</span><span class="tag">Zoom</span><span class="tag">Google Workspace</span></article>
  <article class="card tool-card reveal"><div class="card-icon">📣</div><h3>Marketing & customer relations</h3><p>Manage customer conversations, plan campaigns and understand audience engagement.</p><span class="tag">HubSpot</span><span class="tag">Mailchimp</span><span class="tag">Hootsuite</span></article>
  <article class="card tool-card reveal"><div class="card-icon">🧾</div><h3>Accounting & records</h3><p>Learn about invoicing, bookkeeping, expense records and basic business reporting.</p><span class="tag">QuickBooks</span><span class="tag">Xero</span><span class="tag">FreshBooks</span></article>
  <article class="card tool-card reveal"><div class="card-icon">👥</div><h3>People & team operations</h3><p>Understand recruitment workflows, onboarding, staff records and feedback processes.</p><span class="tag">BambooHR</span><span class="tag">Workday</span><span class="tag">Greenhouse</span></article>
  <article class="card tool-card reveal"><div class="card-icon">📊</div><h3>Data & reporting</h3><p>Turn information into charts, summaries and dashboards to support decisions.</p><span class="tag">Power BI</span><span class="tag">Tableau</span><span class="tag">Excel</span></article>
  <article class="card tool-card reveal"><div class="card-icon">🎨</div><h3>Creative & design</h3><p>Create visual content, presentations, brand assets and web experiences.</p><span class="tag">Canva</span><span class="tag">Design tools</span><span class="tag">Web builders</span></article>
  <article class="card tool-card reveal"><div class="card-icon">🛒</div><h3>E-commerce & websites</h3><p>Explore storefronts, website platforms, hosting and customer experience tools.</p><span class="tag">Store builders</span><span class="tag">Hosting</span><span class="tag">Websites</span></article>
  <article class="card tool-card reveal"><div class="card-icon">⚙️</div><h3>Automation & AI</h3><p>Discover ways to streamline repetitive tasks and use AI responsibly in projects.</p><span class="tag">Workflows</span><span class="tag">AI assistants</span><span class="tag">Chatbots</span></article>
 </div><p id="noTools" class="empty">No categories match that search.</p>
</div></section>

<section class="section" id="faq"><div class="wrap">
 <div class="section-head"><div><div class="kicker">Quick answers</div><h2>Frequently asked questions</h2><p class="sub">Helpful starting points for exploring business and productivity software.</p></div><input id="faqSearch" class="searchbar" type="search" placeholder="Search questions…" aria-label="Search FAQ"></div>
 <div class="faq-list" id="faqList">
  <div class="faq-item"><button class="faq-q">What are productivity tools?<span class="plus">+</span></button><div class="faq-a">Productivity tools are applications that help people organise tasks, manage time, collaborate and keep projects moving. Choose tools based on the actual needs of your project.</div></div>
  <div class="faq-item"><button class="faq-q">How do I choose a task management app?<span class="plus">+</span></button><div class="faq-a">Start with the size of your project, the number of collaborators, ease of use, accessibility, privacy settings and whether the free plan meets your needs. Test with a small project before committing.</div></div>
  <div class="faq-item"><button class="faq-q">What is a CRM?<span class="plus">+</span></button><div class="faq-a">A customer relationship management system helps an organisation keep track of customer interactions, enquiries, follow-ups and service history.</div></div>
  <div class="faq-item"><button class="faq-q">How can AI support a small project?<span class="plus">+</span></button><div class="faq-a">AI tools can help brainstorm, explain concepts, draft and organise content, or automate routine workflows. Review outputs carefully, protect private information and check important facts before using them.</div></div>
  <div class="faq-item"><button class="faq-q">What should I consider before using an online service?<span class="plus">+</span></button><div class="faq-a">Review the provider, terms, privacy policy, permissions, pricing, renewal conditions and independent feedback. Avoid services promising guaranteed income or asking for sensitive information without a clear reason.</div></div>
  <div class="faq-item"><button class="faq-q">Can I preview a website inside this hub?<span class="plus">+</span></button><div class="faq-a">Use the preview buttons for supported websites. Some providers block iframe embedding; if a preview does not load, use the Open in new tab option in the preview toolbar.</div></div>
 </div><p id="noFaq" class="empty">No questions match your search.</p>
</div></section>

<section class="section" id="blog"><div class="wrap">
 <div class="blogbox reveal"><div><div class="kicker">Fresh ideas & resources</div><h2 style="margin:5px 0">My Brands Online</h2><p>Explore articles and resources on digital tools, online business and creator projects.</p></div><div style="display:flex;gap:10px;flex-wrap:wrap"><button class="btn" data-open="blog">Preview blog</button><a class="btn secondary" href="https://mybrandsonline.blogspot.com/" target="_blank" rel="noopener">Open new tab ↗</a></div></div>
</div></section>

<section class="section"><div class="wrap"><div class="cta reveal"><div><h2>Keep learning. Keep building.</h2><p>Start with one useful skill, explore a tool and develop your next digital project step by step.</p></div><button class="btn" data-open="tech">Visit Tech & AI Hub ↗</button></div></div></section>
</main>
<footer class="footer"><div class="wrap footer-inner"><span>© <span id="year"></span> Debeatzgh Digital Hub</span><span>Built for learning, creativity and responsible digital growth.</span></div></footer>

<button class="float-btn" id="quickOpen" aria-label="Open digital creator shop">✦ Explore Shop</button>
<div class="modal" id="previewModal" role="dialog" aria-modal="true" aria-label="Website preview">
 <div class="modal-panel"><div class="modal-head"><span class="modal-title" id="modalTitle">Website preview</span><div class="modal-actions"><button class="iconbtn" id="backBtn" title="Back">←</button><button class="iconbtn" id="forwardBtn" title="Forward">→</button><button class="iconbtn" id="externalBtn">Open tab ↗</button><button class="iconbtn" id="fullBtn">Fullscreen ⛶</button><button class="iconbtn" id="closeBtn" aria-label="Close preview">✕</button></div></div><div class="frame-wrap"><iframe id="previewFrame" title="Website preview" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="fullscreen"></iframe></div><div class="notice">Some websites prevent embedded previews. If the page is blank, choose “Open tab”.</div></div>
</div>
<script>
(()=> {
 const destinations={
  tech:{title:"Tech & AI Hub",url:"https://debeatzgh1.github.io/Tech-and-AI-Hub/"},
  shop:{title:" Digital Shop",url:"https://www.socialcreator.com/techshop/?s=322742"},
  blog:{title:"My Brands Online",url:"https://mybrandsonline.blogspot.com/"}
 };
 const modal=document.getElementById('previewModal'),frame=document.getElementById('previewFrame'),title=document.getElementById('modalTitle');
 let currentUrl='';
 function openPreview(key){
  const item=destinations[key]; if(!item)return;
  currentUrl=item.url; title.textContent=item.title; frame.src=item.url;
  modal.classList.add('show'); document.body.style.overflow='hidden';
  document.getElementById('closeBtn').focus();
 }
 function closePreview(){modal.classList.remove('show');document.body.style.overflow='';frame.src='about:blank'}
 document.querySelectorAll('[data-open]').forEach(b=>b.addEventListener('click',()=>openPreview(b.dataset.open)));
 document.getElementById('quickOpen').addEventListener('click',()=>openPreview('shop'));
 document.getElementById('closeBtn').addEventListener('click',closePreview);
 document.getElementById('externalBtn').addEventListener('click',()=>{if(currentUrl)window.open(currentUrl,'_blank','noopener,noreferrer')});
 document.getElementById('backBtn').addEventListener('click',()=>{try{frame.contentWindow.history.back()}catch(e){}});
 document.getElementById('forwardBtn').addEventListener('click',()=>{try{frame.contentWindow.history.forward()}catch(e){}});
 document.getElementById('fullBtn').addEventListener('click',()=>{const panel=modal.querySelector('.modal-panel');if(!document.fullscreenElement){panel.requestFullscreen?.()}else{document.exitFullscreen?.()}});
 modal.addEventListener('click',e=>{if(e.target===modal)closePreview()});
 document.addEventListener('keydown',e=>{if(e.key==='Escape'&&modal.classList.contains('show'))closePreview()});
 document.querySelectorAll('.faq-q').forEach(btn=>btn.addEventListener('click',()=>btn.parentElement.classList.toggle('open')));
 function filterItems(inputId,containerId,itemSelector,emptyId){
  const input=document.getElementById(inputId),container=document.getElementById(containerId),empty=document.getElementById(emptyId);
  input.addEventListener('input',()=>{const q=input.value.trim().toLowerCase();let count=0;
   container.querySelectorAll(itemSelector).forEach(item=>{const match=item.textContent.toLowerCase().includes(q);item.style.display=match?'':'none';if(match)count++});
   empty.style.display=count?'none':'block';
  });
 }
 filterItems('toolSearch','toolGrid','.tool-card','noTools');
 filterItems('faqSearch','faqList','.faq-item','noFaq');
 document.getElementById('year').textContent=new Date().getFullYear();
 if('IntersectionObserver'in window){
  const observer=new IntersectionObserver(entries=>entries.forEach(entry=>{if(entry.isIntersecting){entry.target.classList.add('visible');observer.unobserve(entry.target)}}),{threshold:.08});
  document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));
 }else{document.querySelectorAll('.reveal').forEach(el=>el.classList.add('visible'))}
})();
</script>
</body>
</html>
