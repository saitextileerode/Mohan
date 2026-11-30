STOCK ROOM - GitHub-ல போடும் முறை
=================================

உள்ளே இருப்பவை:
  index.html, manifest.webmanifest, sw.js, icons/ ஃபோல்டர்
  .github/workflows/deploy.yml  (தானா பப்ளிஷ் பண்ணும் YML)

படிகள்:
  1. GitHub-ல புது repository உருவாக்குங்க (பேர்: stock-room).
  2. ZIP-ஐ unzip பண்ணி, உள்ள இருக்கும் எல்லா ஃபைல்களையும் repository-ல upload பண்ணுங்க.
     .github ஃபோல்டர் போன்ல தெரியலைன்னா:
     Add file > Create new file > பேர்: .github/workflows/deploy.yml
     என்று டைப் பண்ணி, deploy.yml உள்ளடக்கத்தை paste பண்ணுங்க.
  3. Settings > Pages > Source = "GitHub Actions".
  4. Actions டேப்பில் பச்சை டிக் வந்ததும், Settings > Pages-ல லிங்க் கிடைக்கும்.

ஃபோனில் ஆப்பா install:
  Android Chrome: லிங்கை திறந்து, மேல் வலது 3 புள்ளி > "Install app" / "Add to Home screen".
  iPhone Safari: Share > "Add to Home Screen".
  அப்புறம் ஹோம் ஸ்கிரீன்ல "Stock Room" ஐகான் வரும்; தனி ஆப் மாதிரி திறக்கும்.

குறிப்பு: டேட்டா அந்த ஃபோனிலேயே சேவ் ஆகும்.
