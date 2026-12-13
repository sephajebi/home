---
layout: page
title: Long Talks in Combinatorics
permalink: /long-talks-in-combinatorics/
nav: false
---

<style>
/* Translucent navy header, on this page only. */
#navbar {
  background: rgba(16, 25, 43, 0.83) !important;
  padding-top: 12px !important;
  padding-bottom: 12px !important;
}

/* Hide the right-hand links and the mobile menu button. */
#navbarNav,
#navbar .navbar-toggler {
  display: none !important;
}

/* Remove any earlier CSS-generated tower and lettering. */
#navbar .navbar-brand::before,
#navbar .navbar-brand::after {
  content: none !important;
  display: none !important;
}

/* Keep the logo container at its existing size. */
#navbar .navbar-brand {
  display: block !important;
  width: 170px;
  max-width: 100%;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
  background: transparent !important;
}

/* Enlarge the logo by 8% without increasing the bar's height. */
#navbar .navbar-brand img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  background: transparent !important;
  transform: scale(1.3);
  transform-origin: left center;
}
</style>

<script>
(() => {
  const navbar = document.getElementById("navbar");
  const brand = navbar && navbar.querySelector(".navbar-brand");
  if (!brand) return;

  const logo = document.createElement("img");
  logo.src = {{ '/assets/img/long-talks-logo-white.png' | relative_url | jsonify }};
  logo.alt = "Long Talks in Combinatorics";
  logo.width = 1969;
  logo.height = 469;

  // Replace the original name with the logo.
  brand.replaceChildren(logo);

  // Make the logo link to this seminar page.
  brand.href = {{ '/long-talks-in-combinatorics/' | relative_url | jsonify }};
  brand.setAttribute("aria-label", "Long Talks in Combinatorics");

  // Keep a fixed header from covering the page content.
  function reserveHeaderSpace() {
    if (getComputedStyle(navbar).position === "fixed") {
      document.body.style.paddingTop = navbar.offsetHeight + "px";
    }
  }

  reserveHeaderSpace();
  logo.addEventListener("load", reserveHeaderSpace);
  window.addEventListener("resize", reserveHeaderSpace);
})();
</script>





<!-- Font Awesome icons -->
<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">



<style>
.talk {
  display: grid;
  grid-template-columns: 100px 1fr;
  column-gap: 17px;
  width: 65%;
  margin-bottom: 2em;
}

/* Mobile */

@media (max-width: 768px) {
  .talk {
    width: 95%;
    grid-template-columns: 70px 1fr;
    column-gap: 11px;
  }
}

/* Speaker, Title, Abstract and Recording */

.speaker,
.title,
.abstract,
.recording {
  margin-top: 4px;
}

/* Speaker and Title */

.speaker,
.title {
  display: flex;
  align-items: flex-start;
}

/* Speaker and Title icons */

.speaker i,
.title i {
  width: 18px;
  margin-right: 3px;
  text-align: center;
  flex-shrink: 0;
  line-height: inherit;
}

/* Speaker and Title text */

.speaker-text,
.talk-title {
  flex: 1;
  min-width: 0;
  text-align: justify;
}

/* Abstract and Recording */

.abstract summary,
.recording summary {
  cursor: pointer;
  list-style: none;
  width: fit-content;
}

.abstract summary::-webkit-details-marker,
.recording summary::-webkit-details-marker {
  display: none;
}

/* Abstract and Recording text */

.abstract summary span,
.recording summary span {
  /*color: #1c4587;*/
  text-decoration: none;
}

.abstract summary:hover span,
.recording summary:hover span {
  /*color: #1c4587;*/
  text-decoration: underline;
}

/* Abstract and Recording icons */

.abstract summary i,
.recording summary i {
  width: 18px;
  margin-right: 3px;
  text-align: center;
  /*color: #1c4587;*/
}

/* Abstract */

.abstract-text {
  margin-top: 7px;
  width: 100%;
  line-height: 1.4;
  text-align: justify;
}

/* YouTube player */

.video-container {
  margin-top: 7px;
  width: 100%;
  aspect-ratio: 16 / 9;
}

.video-container iframe {
  display: block;
  width: 100%;
  height: 100%;
  border: 0;
}
</style>


<!-- Seminar information below this line. -->




<div style="width: 100%; text-align: justify; margin-bottom:0.8em">
<b>Organizers:</b> <b><a href="https://sites.google.com/view/lior-gishboliner/home">Lior Gishboliner</a></b> and <b><a href="https://www.sepehrhajebi.com">Sepehr Hajebi</a></b>.
</div>

<div style="width: 100%; text-align: justify; margin-bottom:0.8em">
<b>About:</b> This is a combinatorics seminar with little to no pressure from the clock: talks can comfortably run for up to 90 minutes (and sometimes even longer).
</div>

<div style="width: 100%; text-align: justify; margin-bottom:0.8em">
<b>Format:</b> Talks are held on Zoom and will be recorded and posted <b><a href="https://www.youtube.com/@LongTalksinCombinatorics">online</a></b>.
</div>


<div style="width: 100%; text-align: justify; margin-bottom:0.8em">
<b>Schedule:</b> The seminar will run in rounds of 8-10 talks, for as long as speakers and audiences can be found. The schedule for Round 2 is below (as well as information regarding Round 1).
</div>

<div style="width: 100%; text-align: justify; margin-bottom:3em">
<b>Mailing list:</b> Announcements and Zoom information for the talks are sent to the seminar's mailing list. To join the list, please email <b><a href="mailto:sepehr.hajebi@utoronto.ca">this</a></b> address.
</div>


<blockquote>
Round 2 (2027)
</blockquote>

<div style="height: -3px;"></div>

Wednesdays at 10:00 a.m. ET, February 3 to March 31 (except March 3).
<div style="height: 30px;"></div>

<div class="talk">
  <div>
    <b>February 3</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://sites.google.com/view/istvantomon/home?pli=1&authuser=0">István Tomon</a></b> (Umeå University)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>




<div class="talk">
  <div>
    <b>February 10</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://agelos.neocities.org">Agelos Georgakopoulos</a></b> (University of Warwick)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>





<div class="talk">
  <div>
    <b>February 17</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://www.lianayepremyan.com">Liana Yepremyan</a></b> (Emory University)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>





<div class="talk">
  <div>
    <b>February 24</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://sites.google.com/view/raphael-mario-steiner/">Raphael Steiner</a></b> (ETH Zürich)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>





<div class="talk">
  <div>
    <b>March 3</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://www.sfu.ca/~mohar/">Bojan Mohar</a></b> (Simon Fraser University)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>






<div class="talk">
  <div>
    <b>March 10</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://wigderson.ista.ac.at">Yuval Wigderson</a></b> (ISTA)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>


<div class="talk">
  <div>
    <b>March 17</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://www.math.sinica.edu.tw/members/ceb857fa-f0f7-438d-942d-f6d8bd0e6029?page_id=16">Bruce Reed</a></b> (Academia Sinica)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>






<div class="talk">
  <div>
    <b>March 24</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://sites.google.com/view/draganic">Nemanja Draganić</a></b> (Bocconi University)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>






<div class="talk">
  <div>
    <b>March 31</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://www.ucw.cz/~kral/index.html.en">Dan Kráľ</a></b> (Leipzig University)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> TBA</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
       TBA
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      TBA
      <!--<div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>-->
    </details>
  </div>
</div>
<div style="height: 10px;"></div>





<blockquote>
Round 1 (2026)
</blockquote>

<div style="height: -3px;"></div>

Tuesdays at 10:00 a.m. ET, October 6 to December 1 (except October 27).
<div style="height: 30px;"></div>

<div class="talk">
  <div>
    <b>October 6</b>
  </div>

  <div>
    <div class="speaker">
      <i class="fa-solid fa-user"></i>
      <span class="speaker-text"><b>Speaker:</b> <b><a href="https://web.math.princeton.edu/~pds/">Paul Seymour</a></b> (Princeton University)</span>
    </div>
      <div style="height: 3px;"></div>
    <div class="title">
      <i class="fa-solid fa-tag"></i>
      <span class="talk-title"><b>Title:</b> Excluding a series-parallel graph</span>
    </div>
    <div style="height: 3px;"></div>
    <details class="abstract">
      <summary>
        <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
      </summary>
      <div class="abstract-text">
        Two old theorems of Robertson and Seymour say:
        <div style="height: 13px;"></div>
        
(1) For any forest \(H\), the graphs with no \(H\) minor have bounded path-width
(and for any non-forest \(H\), they don't).
<div style="height: 10px;"></div>

(2) For any planar graph \(H\), the graphs with no \(H\) minor have bounded
tree-width (and for any non-planar \(H\), they don't).
<div style="height: 13px;"></div>

What about results in between these? eg what happens if we exclude a
series-parallel graph? In joint work with Maria Chudnovsky, Julien
Codsi, Alex Divoux and Liana Yepremyan, we have been studying this and
found some pretty theorems, which will be surveyed in this talk.
      </div>
    </details>
    <div style="height: 3px;"></div>
    <details class="recording">
      <summary>
        <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
      </summary>
      <div class="video-container">
        <iframe
          src="https://www.youtube.com/embed/S2-xMVt9Ppo"
          title="YouTube video player"
          loading="lazy"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>
    </details>
  </div>
</div>
<div style="height: 10px;"></div>



<div class="talk">
  <div>
    <b>October 13</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://people.math.ethz.ch/~sudakovb/">Benny Sudakov</a></b> (ETH Zürich)</span>
    </div>
     <div style="height: 3px;"></div>
<div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> The Mihail-Vazirani conjecture and strong edge-expansion in random 0/1 polytopes</span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">
We study the edge-expansion of the graph of a random \(0/1\) polytope \(P^d_p\), the convex hull of a random subset of \(\{0,1\}^d\) obtained by retaining each point independently with probability \(p\). This problem, introduced by Gillmann and Kaibel more than twenty years ago, has since attracted substantial attention. We prove that, for every fixed \(\varepsilon>0\) and every \(p\in(0,1-\varepsilon]\), the graph of \(P^d_p\) has edge-expansion \(\Theta(d)\) with high probability, improving the previous best bound of Ferber, Krivelevich, Sales and Samotij and verifying the Mihail--Vazirani conjecture for random \(0/1\) polytopes in a strong form. We further show that the behavior changes sharply at \(p=1/2\): for every fixed \(\varepsilon>0\) and integer \(k\ge 2\), if \(p\le 1/2-\varepsilon\), then the edge-expansion is \(\Omega(d^k)\) with high probability. Thus, random \(0/1\) polytopes exhibit a striking expansion phase transition at \(p=1/2\).
<div style="height: 13px;"></div>
    
This is joint work with Micha Christoph, Sahar Diskin, Lyuben Lichev.
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
  <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>
      <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/MokDcnqUBd4"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
  
</details>
  </div>
</div>
<div style="height: 10px;"></div>





<div class="talk">

  <div>
    <b>October 20</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://sites.google.com/view/oliver-janzer/home">Oliver Janzer</a></b> (EPFL)</span>
    </div>
     <div style="height: 3px;"></div>
    <div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> On the rational exponents conjecture</span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">
    The rational exponents conjecture of Erd&#337;s and Simonovits states that for every rational \(r\in [1,2]\), there exists a graph \(H\) such that \(\mathrm{ex}(n,H)=\Theta(n^r)\). In this talk, I will survey the progress made over the past decade in understanding the extremal number of bipartite graphs and explain how AI built on these advances to complete the proof of the conjecture.
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
 <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>
      <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/o7G4AC8-VH4"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
</details>
  </div>
</div>
<div style="height: 10px;"></div>

<div class="talk">

  <div>
    <b>November 3</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://shohamlet.github.io">Shoham Letzter</a></b> (University College London)</span>
    </div>
     <div style="height: 3px;"></div>
    <div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> An exact minimum codegree threshold for tight Hamilton cycles
</span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">    
A tight Hamilton cycle in a \(k\)-uniform hypergraph is a cyclic ordering of the vertices such that every \(k\) consecutive vertices form an edge. We solve the following problem (for large \(n\)): what is the minimum m such that if \(G\) is a \(k\)-uniform hypergraph on \(n\) vertices whose every \(k-1\) vertices are in at least \(m\) edges (i.e., \(G\) has minimum codegree at least \(m\)), then G has a tight Hamilton cycle? We show that this minimum m is \((n-k+2)/2\), confirming a conjecture of Katona and Kierstead from 1999.
<div style="height: 13px;"></div>
    
Joint work with Richard Lang, Arjun Ranganathan, and Nicolás Sanhueza-Matamala.
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
  <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>
<div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/vgzpJR7-OE4"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
</details>
  </div>

</div>
<div style="height: 10px;"></div>





<div class="talk">

  <div>
    <b>November 10</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://sites.google.com/site/sophiespirkl/">Sophie Spirkl</a></b> (University of Waterloo)</span>
    </div>
     <div style="height: 3px;"></div>
    <div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> Cliques and coloring in tournaments</span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">
    Tournaments are orientations of complete graphs, and many graph theory questions -- in particular, from the world of induced subgraphs -- have analogues in tournaments. In particular, notions of colouring (due to Neumann-Lara) and clique number (Aboulker, Aubian, Charbit, Lopes) exist. I will tell you what these are, as well as some of what we know about them, and questions that remain.
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
  <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>
<div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/T82EE49XIew"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
</details>
  </div>

</div>
<div style="height: 10px;"></div>





<div class="talk">

  <div>
    <b>November 17</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://sites.google.com/view/domagoj-bradac/">Domagoj Bradač</a></b> (EPFL)</span>
    </div>
     <div style="height: 3px;"></div>
    <div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> Off-diagonal Ramsey Numbers</span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">
For positive integers \(s\) and \(k\), the Ramsey number \(r(s,k)\) is the minimum integer \(n\) such that any graph on \(n\) vertices contains a clique of size \(s\) or an independent set of size \(k\). The main focus of this talk will be the asymptotic regime of so-called off-diagonal Ramsey numbers, where the parameter \(s\) is fixed and \(k\) tends to infinity. I will give an overview of the ideas that lead to recent advances on the asymptotic bounds for these numbers. Finally, I will sketch the proof of a recent result determining the exponent of \(r(s,k)\) for any fixed \(s\).
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
  <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>

<div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/E1CADY9wnFo"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
  
</details>
  </div>

</div>
<div style="height: 10px;"></div>





<div class="talk">

  <div>
    <b>November 24</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://web.math.princeton.edu/~mchudnov/">Maria Chudnovsky</a></b> (Princeton University)</span>
    </div>
     <div style="height: 3px;"></div>
    <div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> Induced minors and treewidth
  </span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">
    This talk deals with induced minor obstructions to treewidth.
The natural setup for this problem is to consider the class of graphs
excluding some planar graph, and some complete bipartite graph as induced
minors, and some complete graph as a subgraph. Unfortunately, such classes
still contain graphs of arbitrarily large treewidth. Moreover, a result of
Alecu, Bonnet, Bureo Villafana and Trotignon and its extensions suggest
that there is unlikely to be an elegant characterization of families of
bounded treewidth in terms of induced obstructions.
<div style="height: 13px;"></div>

On the other hand, it is conjectured that graphs in the classes as above have
treewidth bounded by a poly-logarithmic function of their number of
vertices. If true, this will imply the existence of quasi-polynomial time
algorithms for a host of problems on such  classes that are NP-complete in
the general setting.
<div style="height: 13px;"></div>

While this conjecture remains open, in joint work with Julien Codsi, David
Fischer and Daniel Lokshtanov, we were able to prove the existence of a
sub-polynomial bound on treewidth in terms of the number of vertices. This in
turn leads to sub-exponential algorithmic behavior.
<div style="height: 13px;"></div>

In this talk we will discuss some ideas of the proof, and, if time permits,
some results in the more general setting when the bound on the clique size is
removed.
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
  <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>
 <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/p91QCRQPcaA"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
</details>
  </div>

</div>
<div style="height: 10px;"></div>





<div class="talk">

  <div>
    <b>December 8</b>
  </div>

  <div>
    <div class="speaker"><i class="fa-solid fa-user"></i> <span class="speaker-text"><b>Speaker:</b> <b><a href="https://robiscounting.github.io">Rob Morris</a></b> (IMPA)</span>
    </div>
     <div style="height: 3px;"></div>
    <div class="title"><i class="fa-solid fa-tag"></i>
  <span class="talk-title"><b>Title:</b> Containers for large sparse graphs</span>
</div>
    <div style="height: 3px;"></div>
<details class="abstract">
  <summary>
    <i class="fa-regular fa-file-lines"></i><span><b>Abstract</b></span>
  </summary>
  <div class="abstract-text">
    A couple of years ago, Campos and Samotij introduced a new container theorem that does not depend on the uniformity of the hypergraph. This container theorem was used by Aragao, Campos, Dahia, Filipe and Marciano to prove that induced Ramsey numbers are exponential, and in this talk I will discuss some further applications of the method.
<div style="height: 13px;"></div>

Based on joint work with Marcelo Campos, Patrick Morris and Oliver Riordan, and also on work of Campos-Samotij, Aragao-Campos-Dahia-Filipe-Marciano, Campos-Cheng and Campos-Dahia-Marciano-Mota.
  </div>
</details>
    <div style="height: 3px;"></div>
    <details class="recording">
  <summary>
    <i class="fa-brands fa-youtube"></i><span><b>Recording</b></span>
  </summary>
  <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/QFanGDgi9NQ"
      title="YouTube video player"
      loading="lazy"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe></div>
  
</details>
  </div>

</div>


