# Embedding the map

Copy this responsive embed code into your website. It uses the published map URL and automatically adjusts the iframe height.

```html
<iframe title="COVID-19 vaccination rate among people aged 80 and over" aria-label="Map" id="map-covid19-vaccination-80plus" src="https://map-covid19-vaccination-80plus.netlify.app/?view=fullscreen&amp;lang=en" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="624"></iframe>
<script type="text/javascript">
window.addEventListener("message", function (event) {
  if (event.origin !== "https://map-covid19-vaccination-80plus.netlify.app") return;
  var height = Number(event.data && event.data.height);
  if (Number.isFinite(height) && height > 0) {
    document.getElementById("map-covid19-vaccination-80plus").height = height + "px";
  }
}, false);
</script>
```

The default language is English (`lang=en`). For German, change it to `lang=de`; other supported language codes can be used in the same way.
