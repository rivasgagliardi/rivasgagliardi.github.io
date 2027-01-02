---
layout: about
title: Über mich
permalink: /
subtitle: "Literaturwissenschaftlerin, Romanistin"
profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
selected_papers: true
social: true
announcements:
  enabled: true
  scrollable: true
  limit: 5
latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<link rel="stylesheet" href="/assets/css/custom.css">
<script src="/assets/js/custom.js"></script>

<style>
h2:has(> a[href="/publications/"]) {
  font-size: 0;
  margin-top: 2.5rem;
}
h2:has(> a[href="/publications/"])::before {
  content: "Neueste Publikationen";
  font-size: 1.5rem;
}
h2:has(> a[href="/news/"]) {
  font-size: 0;
}
h2:has(> a[href="/news/"])::before {
  content: "Aktuelles";
  font-size: 1.5rem;
}
.contact-icons i {
  font-size: 1.3rem;
}
.contact-icons {
  gap: 0.9rem;
}
.col.abbr {
  display: none;
}
.clearfix {
  margin-bottom: 2.5rem;
}
.clearfix p {
  font-size: 1.0625rem;
}
.news-title {
  pointer-events: none;
  color: inherit;
  text-decoration: none;
  cursor: default;
}
#gagliardi2026tropischer .links::after {
  content: "Open Access";
  display: inline-block;
  margin-left: 8px;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #fff;
  background-color: #2e7d32;
  border-radius: 4px;
}
</style>

<script>
document.addEventListener('DOMContentLoaded', function () {
  setupAboutColumns();
  insertLangSwitcher('/', '/pt/', '/en/', 'de');
    document.querySelectorAll('.news-title').forEach(function (a) {
    if (a.textContent.indexOf('Folha de S.Paulo') !== -1) {
      var s = document.createElement('span');
      s.innerHTML = a.textContent.replace('Folha de S.Paulo, Ilustríssima', '<a href="https://www1.folha.uol.com.br/ilustrissima/2026/12/texto-de-anatol-rosenfeld-inedito-em-portugues-reflete-ascensao-nazista.shtml" target="_blank" rel="noopener">Folha de S.Paulo, Ilustríssima</a>');
      a.replaceWith(s);
    }
  });
  var monthMapDe = {Jan:'Januar', Feb:'Februar', Mar:'März', Apr:'April', May:'Mai', Jun:'Juni', Jul:'Juli', Aug:'August', Sep:'September', Oct:'Oktober', Nov:'November', Dec:'Dezember'};
  document.querySelectorAll('.news th').forEach(function (th) {
    var m = th.textContent.trim().match(/^([A-Za-z]{3})\s+(\d{1,2}),\s+(\d{4})$/);
    if (m && monthMapDe[m[1]]) {
      th.textContent = m[2] + '. ' + monthMapDe[m[1]] + ' ' + m[3];
    }
  });
});
</script>

Ich arbeite vergleichend zu den französisch-, spanisch- und portugiesischsprachigen Literaturen vom 16. bis zum 19. Jahrhundert. In Forschung und Lehre beschäftige ich mich mit weiblicher Autorschaft, mit Erzähltheorie und mit dem Realismus in Brasilien, Frankreich und Spanien, stets aus der Perspektive einer Sozialgeschichte der literarischen Formen. Daneben gelten meine Interessen der Literaturgeschichtsschreibung des 19. und der Literaturkritik des 20. Jahrhunderts. In der Archivarbeit an mehrsprachigen Nachlässen gehe ich dem Wissenstransfer zwischen der deutschsprachigen und der romanischen Welt nach. Zurzeit bin ich Gastwissenschaftlerin am [Portugiesisch-Brasilianischen Institut der Universität zu Köln](https://pbi.phil-fak.uni-koeln.de/personen/wissenschaftliche-mitarbeiterinnen/laura-rivas-gagliardi) und arbeite an meiner Habilitationsschrift.

Mein Habilitationsprojekt trägt den Arbeitstitel [*Hardiesse, libertà, licencia. Bedingungen weiblicher Rede bei Marguerite de Navarre, Moderata Fonte und María de Zayas*](/projects/1_frauenbilder/). In den Werken dieser Autorinnen kommt eine gesellige Runde zusammen, in der Frauen sprechen und urteilen. Ich untersuche, welche Regeln das Gespräch in diesen Runden ordnen und wie Frauen in ihnen das Wort ergreifen.

Von 2021 bis 2024 leitete ich an der Universität zu Köln [ein von der DFG gefördertes Forschungsprojekt](/projects/2_dfg/) auf [eigener Stelle](https://gepris.dfg.de/gepris/projekt/459579268), das der kritischen Methode von Mário de Andrade, Antonio Candido und Roberto Schwarz galt. Mich interessierte, wie in Brasilien eine Kritik entstanden ist, die die literarische Form als gesellschaftlichen Prozess liest. Aus dem Projekt sind die von mir herausgegebene deutsche Ausgabe von Roberto Schwarz' *Ein Meister an der Peripherie des Kapitalismus* und der von mir mitherausgegebene Band *Roberto Schwarz Beyond Borders* hervorgegangen.

Aus dieser Arbeit wiederum ist meine Beschäftigung mit dem Literaturwissenschaftler [Anatol Rosenfeld](/projects/6_rosenfeld/) erwachsen: in Berlin ausgebildet, wurde er in São Paulo zu einer zentralen Figur der brasilianischen Kritik. Ich lese ihn aus komparatistischer Perspektive neu, auf der Grundlage seiner Archive in der Casa do Povo in São Paulo und in Deutschland. In diesen Archiven habe ich Texte aus seiner Berliner Zeit aufgefunden. Auf diesem Weg habe ich eine Kollegin Rosenfelds entdeckt: die deutsche Soziologin Irmgard Lang, eine von der Forschung bis dahin vollständig übergangene Brasilienforscherin. Ihren Werdegang und ihr Werk konnte ich im Universitätsarchiv Mainz und im Bundesarchiv Koblenz erstmals rekonstruieren.

[Meine Promotion](/projects/3_wolf/) untersucht das literaturpolitische Projekt des Wiener Romanisten Ferdinand Wolf, dessen *Le Brésil littéraire* 1863 als erste Geschichte der brasilianischen Literatur erschien: auf Deutsch verfasst, auf Französisch gedruckt. In Wolfenbüttel, Wien und Rio de Janeiro habe ich die Dokumente zu seiner Entstehung aufgefunden und ediert. Sie widerlegen den brasilianischen Konsens, das Buch sei eine Auftragsarbeit Kaiser Pedros II. gewesen, und zeigen stattdessen, wie die brasilianische Literatur in das habsburgische Projekt kolonialer Expansion eingegliedert wird.

Ich habe in São Paulo und in Berlin studiert: Portugiesische und Französische Philologie an der Universität von São Paulo, danach Angewandte Literaturwissenschaft und die Promotion (2019) an der Freien Universität Berlin. Als Postdoktorandin forschte ich am Institute of Latin American Studies in London und an der Universität von São Paulo, bevor ich 2021 meine Stelle an der Universität zu Köln antrat.
