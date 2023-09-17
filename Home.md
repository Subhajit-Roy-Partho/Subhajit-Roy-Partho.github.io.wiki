Welcome to the Subhajit-Roy-Partho.github.io wiki!

This is for my own learning and personal purpose only.

Script for Hypothesis in any browser:

```javascript
javascript:(function(){window.hypothesisConfig=function(){return{showHighlights:true,appType:'bookmarklet'};};var d=document,s=d.createElement('script');s.setAttribute('src','https://hypothes.is/embed.js');d.body.appendChild(s)})();
```