<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Musée des Mathématiques — Musée virtuel</title>
  <meta name="description" content="Musée virtuel des mathématiques : règles, grands mathématiciens, portraits, citations et ressources.">
  <meta name="keywords" content="mathématiques, musée, math, scientifiques, biographies, citations, photos">
  <style>
    :root{--bg:#0f172a;--card:#0b1220;--accent:#8b5cf6;--muted:#94a3b8;--glass:rgba(255,255,255,0.04)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial; background:linear-gradient(180deg,#07102a 0%, #0b1220 100%);color:#e6eef8}
    header{padding:28px;display:flex;align-items:center;gap:18px}
    .brand{display:flex;flex-direction:column}
    h1{margin:0;font-size:clamp(20px,3.6vw,36px);letter-spacing:-0.5px}
    p.lead{margin:6px 0 0;color:var(--muted)}
    .container{max-width:1100px;margin:30px auto;padding:16px}
    .grid{display:grid;grid-template-columns:1fr 360px;gap:24px}
    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:14px;padding:18px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    nav.card{position:sticky;top:18px;height:fit-content}
    .rule{margin-bottom:10px;padding:12px;border-radius:8px;background:var(--glass);color:#dce9ff}
    .scientist{display:flex;gap:12px;padding:12px;border-radius:10px;margin-bottom:12px;background:linear-gradient(90deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01))}
    .portrait{width:92px;height:92px;border-radius:8px;object-fit:cover;flex-shrink:0;background:#071127}
    .smeta{display:flex;flex-direction:column;justify-content:center}
    h2{margin:0 0 6px 0}
    .quote{font-style:italic;color:#cfe6ff;margin-top:8px}
    footer{margin-top:24px;padding:18px;text-align:center;color:var(--muted);font-size:14px}
    .search{display:flex;gap:8px;margin-bottom:12px}
    input[type="search"]{flex:1;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    button.cta{background:linear-gradient(90deg,var(--accent),#06b6d4);border:none;padding:10px 14px;border-radius:8px;color:#021024;font-weight:600}
    .grid-two{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px}
    blockquote{margin:12px 0;padding:12px;border-left:4px solid rgba(139,92,246,0.5);background:rgba(255,255,255,0.02);border-radius:6px}
    @media(max-width:880px){.grid{grid-template-columns:1fr}.portrait{width:72px;height:72px}}
  </style>
</head>
<body>
  <header class="container">
    <div class="brand">
      <h1>Musée des Mathématiques — Musée Virtuel</h1>
      <p class="lead">Règles, portraits de mathématiciens, citations et images (versions libres). Langue : Français.</p>
    </div>
  </header>

  <main class="container">
    <div class="grid">
      <section class="card">
        <h2>À propos</h2>
        <p>Bienvenue au <strong>Musée des Mathématiques</strong> — un site éducatif conçu pour présenter des règles importantes, des profils de grands mathématiciens, leurs citations célèbres, et des portraits (liens vers images libres de droits). Ce site est pensé pour l'enseignement, l'inspiration et la recherche personnelle.</p>

        <h3 style="margin-top:18px">Règles du musée</h3>
        <div class="rule">1. Respecter la rigueur : toute affirmation doit être sourcée lorsque possible.</div>
        <div class="rule">2. Crédits des images : utiliser des photos provenant de sources libres (Wikimedia Commons, Bibliothèques numériques) et afficher la licence.</div>
        <div class="rule">3. Usage pédagogique : le contenu est libre pour l'enseignement non commercial ; contactez-nous pour tout usage commercial.</div>
        <div class="rule">4. Langue principale : français — traductions disponibles sur demande.</div>
        <div class="rule">5. Accessibilité : respecter les contrastes et fournir des textes alternatifs pour chaque image.</div>

        <h3 style="margin-top:18px">Navigation rapide</h3>
        <div class="grid-two">
          <a href="#scientifiques" style="text-decoration:none"><div class="rule">Mathématiciens</div></a>
          <a href="#citations" style="text-decoration:none"><div class="rule">Citations</div></a>
          <a href="#galerie" style="text-decoration:none"><div class="rule">Galerie</div></a>
          <a href="#ressources" style="text-decoration:none"><div class="rule">Ressources</div></a>
        </div>

        <h3 style="margin-top:18px">Rechercher</h3>
        <div class="search"><input id="search" type="search" placeholder="Rechercher un mathématicien, un mot-clé..."><button class="cta" onclick="applySearch()">Rechercher</button></div>

        <h3 id="citations" style="margin-top:18px">Citations choisies</h3>
        <blockquote>"Les mathématiques sont la reine des sciences." — <em>Carl Friedrich Gauss</em></blockquote>
        <blockquote>"Une équation pour moi n'a de sens que si elle exprime une pensée de Dieu." — <em>Srinivasa Ramanujan</em></blockquote>
        <blockquote>"La géométrie est la branche de la connaissance qui le plus souvent conduit à la vérité." — <em>Euclide (attribué)</em></blockquote>

        <h3 style="margin-top:18px">But pédagogique</h3>
        <p>L'objectif est d'offrir un point d'entrée accessible aux élèves, enseignants et curieux : biographies synthétiques, images avec crédits et citations en français, pour favoriser la diffusion des mathématiques.</p>

      </section>

      <aside class="card" id="sidebar">
        <h3>Sommaire</h3>
        <ul style="padding-left:16px;color:var(--muted)">
          <li><a href="#scientifiques" style="color:inherit;text-decoration:none">Mathématiciens</a></li>
          <li><a href="#galerie" style="color:inherit;text-decoration:none">Galerie</a></li>
          <li><a href="#ressources" style="color:inherit;text-decoration:none">Ressources</a></li>
          <li><a href="#contact" style="color:inherit;text-decoration:none">Contact</a></li>
        </ul>

        <h3 style="margin-top:12px">Contact</h3>
        <p style="color:var(--muted);font-size:14px">Pour contributions, corrections ou crédits d'images : <strong>contact@muséedmaths.example</strong> (remplacer par une vraie adresse).</p>

      </aside>
    </div>

    <section class="card" style="margin-top:18px" id="scientifiques">
      <h2>Grands mathématiciens (sélection)</h2>

      <!-- NOTE: Remplacez les URLs d'image ci-dessous par des liens Wikimedia Commons valides ou vos propres images libres. -->

      <article class="scientist">
        <img class="portrait" src="https://upload.wikimedia.org/wikipedia/commons/8/84/Carl_Friedrich_Gauss.jpg" alt="Carl Friedrich Gauss" onerror="this.style.opacity=0.6">
        <div class="smeta">
          <strong>Carl Friedrich Gauss (1777–1855)</strong>
          <div style="color:var(--muted);font-size:14px">Mathématicien allemand, connu pour ses travaux en théorie des nombres, analyse et géodésie.</div>
          <div class="quote">« Les mathématiques sont la reine des sciences. »</div>
        </div>
      </article>

      <article class="scientist">
        <img class="portrait" src="https://upload.wikimedia.org/wikipedia/commons/9/9a/Leonhard_Euler.jpg" alt="Leonhard Euler" onerror="this.style.opacity=0.6">
        <div class="smeta">
          <strong>Leonhard Euler (1707–1783)</strong>
          <div style="color:var(--muted);font-size:14px">Un des plus prolifiques mathématiciens ; contributions en analyse, théorie des graphes, topologie et mécanique.</div>
          <div class="quote">« Introduisons une notation claire et la pensée progresse. » (traduction libre)</div>
        </div>
      </article>

      <article class="scientist">
        <img class="portrait" src="https://upload.wikimedia.org/wikipedia/commons/6/6a/Isaac_Newton.jpg" alt="Issac Newton" onerror="this.style.opacity=0.6">
        <div class="smeta">
          <strong>Isaac Newton (1643–1727)</strong>
          <div style="color:var(--muted);font-size:14px">Mathématicien et physicien anglais : calcul infinitésimal, lois du mouvement, gravitation universelle.</div>
          <div class="quote">« Si j'ai vu plus loin, c'est en me tenant sur les épaules des géants. »</div>
        </div>
      </article>

      <article class="scientist">
        <img class="portrait" src="https://upload.wikimedia.org/wikipedia/commons/5/5e/Srinivasa_Ramanujan.jpg" alt="Srinivasa Ramanujan" onerror="this.style.opacity=0.6">
        <div class="smeta">
          <strong>Srinivasa Ramanujan (1887–1920)</strong>
          <div style="color:var(--muted);font-size:14px">Mathématicien indien célèbre pour ses contributions aux fonctions modulaires et aux séries infinies.</div>
          <div class="quote">« Une équation pour moi n'a de sens que si elle exprime une pensée de Dieu. »</div>
        </div>
      </article>

      <article class="scientist">
        <img class="portrait" src="https://upload.wikimedia.org/wikipedia/commons/7/76/Emmy_Noether.jpg" alt="Emmy Noether" onerror="this.style.opacity=0.6">
        <div class="smeta">
          <strong>Emmy Noether (1882–1935)</strong>
          <div style="color:var(--muted);font-size:14px">Pionnière de l'algèbre abstraite et de la théorie des anneaux ; sa théorie lie symétries et lois de conservation en physique.</div>
          <div class="quote">« Sans Noether, certaines théories modernes n'existeraient pas. » (commentaire historique)</div>
        </div>
      </article>

      <article class="scientist">
        <img class="portrait" src="https://upload.wikimedia.org/wikipedia/commons/a/a5/Carl_Siegfried_Gauss.jpg" alt="Portrait" onerror="this.style.opacity=0.6">
        <div class="smeta">
          <strong>Sophie Germain (1776–1831)</strong>
          <div style="color:var(--muted);font-size:14px">Contribua à la théorie des nombres et à l'élasticité ; figure importante pour l'histoire des femmes en mathématiques.</div>
          <div class="quote">« Les mathématiques sont un instrument essentiel pour comprendre la nature. » (paraphrase)</div>
        </div>
      </article>

      <p style="color:var(--muted);font-size:13px;margin-top:12px">Remarque : les images ci-dessus utilisent des URLs d'exemple (Wikimedia). Remplacez-les par des liens valides et affichez les crédits/licences sous chaque image si nécessaire.</p>

    </section>

    <section class="card" id="galerie" style="margin-top:18px">
      <h2>Galerie</h2>
      <p>Cette galerie montre des portraits historiques et des photos d'archives. Pour chaque image, indiquez la source (par ex. <em>Wikimedia Commons</em>) et la licence (public domain, CC BY, etc.).</p>

      <div class="grid-two" style="margin-top:12px">
        <figure style="background:var(--glass);padding:8px;border-radius:8px"><img src="https://upload.wikimedia.org/wikipedia/commons/d/d2/Euclid.jpg" alt="Euclide" style="width:100%;height:160px;object-fit:cover;border-radius:6px"><figcaption style="margin-top:8px;color:var(--muted);font-size:13px">Euclide — image illustrative (vérifier licence)</figcaption></figure>
        <figure style="background:var(--glass);padding:8px;border-radius:8px"><img src="https://upload.wikimedia.org/wikipedia/commons/1/19/Archimedes.jpg" alt="Archimede" style="width:100%;height:160px;object-fit:cover;border-radius:6px"><figcaption style="margin-top:8px;color:var(--muted);font-size:13px">Archimède — image illustrative (vérifier licence)</figcaption></figure>
        <figure style="background:var(--glass);padding:8px;border-radius:8px"><img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/Sophus_Lie.jpg" alt="Sophus Lie" style="width:100%;height:160px;object-fit:cover;border-radius:6px"><figcaption style="margin-top:8px;color:var(--muted);font-size:13px">Portraits — crédits à ajouter</figcaption></figure>
        <figure style="background:var(--glass);padding:8px;border-radius:8px"><img src="https://upload.wikimedia.org/wikipedia/commons/3/3e/Paul_Erdos.jpg" alt="Paul Erdos" style="width:100%;height:160px;object-fit:cover;border-radius:6px"><figcaption style="margin-top:8px;color:var(--muted);font-size:13px">Paul Erdős — illustration</figcaption></figure>
      </div>

      <p style="color:var(--muted);margin-top:12px">Conseil : pour obtenir des images réelles et libres, rendez-vous sur <em>Wikimedia Commons</em> et copiez l'URL de téléchargement (format `https://upload.wikimedia.org/...`). Insérez ensuite l'URL dans les balises `<img>` ci-dessus.</p>
    </section>

    <section class="card" id="ressources" style="margin-top:18px">
      <h2>Ressources et crédits</h2>
      <ul style="color:var(--muted)">
        <li>Wikimedia Commons — grande source d'images historiques et de portraits.</li>
        <li>Gallica / Bibliothèques nationales pour les archives numérisées.</li>
        <li>Ouvrages et articles pour les biographies (à citer lorsque vous publiez).</li>
      </ul>

      <h3 style="margin-top:12px">SEO et indexation par Google</h3>
      <p>Pour que Google indexe votre site : fournir un fichier <code>robots.txt</code> autorisant l'accès, créer un <code>sitemap.xml</code>, utiliser des méta-tags descriptifs et héberger le site sur une adresse publique (GitHub Pages, Netlify, Vercel, etc.). Assurez-vous que le site est accessible via HTTP(S) et que les images ne bloquent pas les robots par licence.</p>

      <h3 style="margin-top:12px" id="contact">Contact & contribution</h3>
      <p style="color:var(--muted)">Envoyez corrections, biographies supplémentaires ou images : <strong>contact@muséedmaths.example</strong></p>
    </section>

    <footer>
      <div>© Musée des Mathématiques — site éducatif. Traductions en français incluses.</div>
    </footer>
  </main>

  <script>
    function applySearch(){
      const q = document.getElementById('search').value.toLowerCase().trim();
      if(!q){alert('Tapez un nom ou un mot-clé.');return}
      const items = document.querySelectorAll('.scientist');
      let found=false;
      items.forEach(i=>{
        const text = i.innerText.toLowerCase();
        if(text.includes(q)){i.style.display='flex';found=true}else{i.style.display='none'}
      });
      if(!found)alert('Aucun résultat pour "'+q+'".');
    }
  </script>
</body>
</html>

