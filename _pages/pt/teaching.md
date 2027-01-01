---
layout: page
permalink: /pt/teaching/
title: Ensino
nav: false
---

<style>
.year-label {
  margin-top: 2.5rem;
  border-bottom: 1px solid var(--global-divider-color);
  padding-bottom: 0.5rem;
}
.course-card {
  border-left: 3px solid var(--global-theme-color);
  padding-left: 1rem;
  margin-bottom: 1.5rem;
}
.course-card h3 {
  margin: 0 0 0.2rem;
  font-size: 1.05rem;
}
.course-meta {
  font-size: 0.85rem;
  opacity: 0.7;
  margin-bottom: 0.3rem;
}
.course-desc {
  margin: 0;
  font-size: 0.95rem;
}
.lang-switcher {
  font-size: 0.8rem;
  white-space: nowrap;
  margin-left: auto;
  margin-right: 0.75rem;
  align-self: center;
}
.lang-switcher a {
  opacity: 0.55;
  border-bottom: none;
  color: var(--global-text-color);
}
.lang-switcher a.active {
  opacity: 1;
  font-weight: 600;
  pointer-events: none;
}
</style>

<script>
document.addEventListener('DOMContentLoaded', function () {
  var map = {
    '/': { text: 'Sobre mim', href: '/pt/' },
    '/books/': { text: 'Livros', href: '/pt/books/' },
    '/publications/': { text: 'Publicações', href: '/pt/publications/' },
    '/projects/': { text: 'Projetos de pesquisa', href: '/pt/projects/' },
    '/cv/': { text: 'Currículo', href: '/pt/cv/' },
    '/teaching/': { text: 'Ensino', href: '/pt/teaching/' }
  };
  document.querySelectorAll('#navbar .nav-link').forEach(function (a) {
    var path = new URL(a.href).pathname;
    if (map[path]) {
      a.childNodes[0].textContent = map[path].text + ' ';
      a.href = map[path].href;
    }
  });

  var container = document.querySelector('#navbar .container');
  var toggler = document.querySelector('#navbar .navbar-toggler');
  if (container && toggler) {
    var langDiv = document.createElement('div');
    langDiv.className = 'lang-switcher';
    langDiv.innerHTML = '<a href="/teaching/">DE</a> · <a href="/pt/teaching/" class="active">PT</a> · <a href="/en/teaching/">EN</a>';
    container.insertBefore(langDiv, toggler);
  }
});
</script>

<h2 class="year-label">2026</h2>

<div class="course-card">
  <h3>Brazil after Independence: Culture, Society and the Debate of the 1950s–1970s</h3>
  <div class="course-meta">Semestre de inverno 2026/27 · com Prof. Dr. Jorge Grespan · UzK</div>
  <p class="course-desc">Seminário avançado sobre o debate acerca da sociedade brasileira após a Independência, a partir de Antonio Candido, Florestan Fernandes e Emília Viotti da Costa, antes e depois do golpe de 1964.</p>
</div>

<div class="course-card">
  <h3>Romane von Frauen aus dem 19. Jahrhundert - Sand, Caballero und Lopes de Almeida</h3>
  <div class="course-meta">Semestre de verão 2026 · UzK</div>
  <p class="course-desc">Seminário avançado sobre autoras do século XIX e sua contribuição para o discurso literário da época.</p>
</div>

<h2 class="year-label">2025</h2>

<div class="course-card">
  <h3>Personagens femininas do romantismo ao realismo nas literaturas francesa, espanhola e brasileira</h3>
  <div class="course-meta">Semestre de inverno 2025/26 · USP</div>
  <p class="course-desc">Seminário avançado sobre figuras femininas entre o Romantismo e o Realismo, em perspectiva transatlântica comparada.</p>
</div>

<div class="course-card">
  <h3>Kolonisation und Emanzipation - Roberto Schwarz und die Herausforderungen der Kritischen Theorie</h3>
  <div class="course-meta">Semestre de inverno 2025/26 · com Prof. Dr. Jorge Grespan · UzK</div>
  <p class="course-desc">Seminário avançado sobre o método crítico de Roberto Schwarz no contexto da Teoria Crítica.</p>
</div>

<div class="course-card">
  <h3>Das Leben der Frauen in den Romanen von Balzac, Clarín und Alencar</h3>
  <div class="course-meta">Semestre de inverno 2025/26 · UzK</div>
  <p class="course-desc">Seminário introdutório sobre a representação literária da realidade feminina nos romances francês, espanhol e brasileiro.</p>
</div>

<div class="course-card">
  <h3>Der Realismus bei Eça de Queirós, Émile Zola und Pardo Bazán</h3>
  <div class="course-meta">Semestre de verão 2025 · UzK</div>
  <p class="course-desc">Seminário introdutório sobre o Realismo comparado nas literaturas portuguesa, francesa e espanhola.</p>
</div>

<h2 class="year-label">2024</h2>

<div class="course-card">
  <h3>Kino Latino</h3>
  <div class="course-meta">Semestre de verão 2024 · com Dr. Janek Scholz · UzK</div>
  <p class="course-desc">Seminário sobre cinema latino-americano em diálogo com a literatura e a sociedade.</p>
</div>

<div class="course-card">
  <h3>Die weiblichen Protagonistinnen von Flaubert, Galdós und Machado de Assis</h3>
  <div class="course-meta">Semestre de inverno 2024/25 · UzK</div>
  <p class="course-desc">Seminário avançado sobre protagonistas femininas no romance francês, espanhol e brasileiro do século XIX.</p>
</div>

<div class="course-card">
  <h3>Malandragem e volubilidade</h3>
  <div class="course-meta">Semestre de inverno 2024/25 · com Prof. Dr. Jorge Grespan · USP</div>
  <p class="course-desc">Seminário avançado sobre conceitos centrais da crítica literária de Roberto Schwarz.</p>
</div>

<div class="course-card">
  <h3>Einführung in die Literaturwissenschaft Portugiesisch</h3>
  <div class="course-meta">Semestre de inverno 2024/25 · UzK</div>
  <p class="course-desc">Curso introdutório aos métodos e conceitos dos estudos literários, com foco na literatura de língua portuguesa.</p>
</div>

<h2 class="year-label">2020</h2>

<div class="course-card">
  <h3>História literária e ideologia no século XIX</h3>
  <div class="course-meta">Semestre de verão 2020 · USP</div>
  <p class="course-desc">Seminário avançado sobre a dimensão ideológica da historiografia literária no século XIX.</p>
</div>
