# Stats Preview Card Component

![Version Desktop](C:/Users/Admin/.gemini/antigravity/brain/f8f04584-fed0-443b-bb13-cad6dbbe8934/desktop_preview_1766964895661.png)

## 📋 Table des matières

- [Aperçu](#aperçu)
  - [Le défi](#le-défi)
  - [Captures d'écran](#captures-décran)
  - [Liens](#liens)
- [Mon processus](#mon-processus)
  - [Construit avec](#construit-avec)
  - [Ce que j'ai appris](#ce-que-jai-appris)
  - [Développement continu](#développement-continu)
- [Auteur](#auteur)
- [Remerciements](#remerciements)

## 📖 Aperçu

### Le défi

Ce projet est un défi de [Frontend Mentor](https://www.frontendmentor.io) qui consiste à créer un composant de carte de prévisualisation de statistiques. L'objectif est de reproduire le design fourni et de le rendre aussi proche que possible du design original.

Les utilisateurs doivent pouvoir :

- ✅ Voir une mise en page optimale selon la taille de l'écran de leur appareil
- ✅ Visualiser des statistiques clés de manière attrayante
- ✅ Profiter d'une interface responsive (mobile et desktop)

### Captures d'écran

````carousel
![Version Desktop - Le composant affiche une carte élégante avec des statistiques sur fond sombre](C:/Users/Admin/.gemini/antigravity/brain/f8f04584-fed0-443b-bb13-cad6dbbe8934/desktop_preview_1766964895661.png)

<!-- slide -->

![Version Mobile - Le composant s'adapte parfaitement aux petits écrans](C:/Users/Admin/.gemini/antigravity/brain/f8f04584-fed0-443b-bb13-cad6dbbe8934/mobile_preview_screenshot_1766964943702.png)
````

### Liens

- 🔗 **Solution URL:** [Voir sur Frontend Mentor](https://www.frontendmentor.io/solutions/)
- 🌐 **Live Site URL:** [Démo en direct](https://overallfall.github.io/stats-preview-card-component-main/)
- 💻 **Repository GitHub:** [Code source](https://github.com/Overallfall/stats-preview-card-component-main)

## 🛠️ Mon processus

### Construit avec

- **HTML5 sémantique** - Structure claire et accessible
- **CSS3 personnalisé** - Styles modernes et variables CSS
- **Flexbox** - Mise en page flexible et responsive
- **Mobile-first workflow** - Approche mobile d'abord
- **Google Fonts** - Typographies Inter et Lexend Deca
- **Design responsive** - Adaptation parfaite sur tous les écrans

### Ce que j'ai appris

Ce projet m'a permis de renforcer mes compétences en :

1. **Variables CSS** - Utilisation de variables personnalisées pour une meilleure maintenabilité :

```css
:root {
  --very-dark-blue: hsl(233, 47%, 7%);
  --dark-blue: hsl(244, 38%, 16%);
  --soft-violet: hsl(277, 64%, 61%);
}
```

2. **Overlay avec blend-mode** - Création d'un effet de superposition colorée sur l'image :

```css
.overlay {
  background-color: var(--soft-violet);
  opacity: 0.7;
  mix-blend-mode: multiply;
}
```

3. **Responsive Design** - Adaptation fluide entre mobile et desktop avec media queries :

```css
@media (min-width: 768px) {
  .card {
    flex-direction: row;
  }
}
```

4. **Flexbox avancé** - Utilisation de `flex-direction: column-reverse` pour inverser l'ordre des éléments sur mobile tout en gardant un HTML sémantique.

### Développement continu

Pour les prochains projets, je souhaite me concentrer sur :

- 🎨 **Animations CSS** - Ajouter des transitions et animations subtiles
- ♿ **Accessibilité** - Améliorer l'accessibilité avec ARIA labels
- ⚡ **Performance** - Optimiser le chargement des images
- 🎯 **JavaScript** - Ajouter de l'interactivité aux composants

## 👨‍💻 Auteur

- **Frontend Mentor** - [@Overallfall](https://www.frontendmentor.io/profile/Overallfall)
- **GitHub** - [@Overallfall](https://github.com/Overallfall)
- **Nom** - Mukoko Wa Katamba

## 🙏 Remerciements

Merci à [Frontend Mentor](https://www.frontendmentor.io) pour ce défi stimulant qui m'a permis de pratiquer mes compétences en développement frontend et de créer un composant réutilisable et responsive.

---

> [!NOTE]
> Ce projet fait partie de ma formation continue en développement web frontend. N'hésitez pas à consulter mes autres projets sur mon [profil GitHub](https://github.com/Overallfall) !
