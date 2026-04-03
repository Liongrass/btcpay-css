# BTCPay CSS Themes

A collection of custom CSS themes for [BTCPay Server](https://btcpayserver.org) storefronts, point-of-sale apps, and crowdfund pages. Each theme transforms the complete visual experience using the BTCPay CSS custom property system.

---

## How to Use

### Step 1 — Host the CSS file

Upload your chosen `.css` file to any public HTTPS URL, for example:

- Your own web server
- A GitHub Gist (use the "Raw" URL)
- A CDN like Cloudflare R2, AWS S3, or jsDelivr

### Step 2 — Apply the theme in BTCPay Server

1. Log in to your BTCPay Server instance.
2. Navigate to your **Store → Point of Sale** (or **Crowdfund**) app.
3. Open the app's **Settings** tab.
4. Find the **Custom CSS** field (sometimes labelled "Stylesheet URL" or "Custom Stylesheet").
5. Paste the full public URL to your `.css` file.
6. Save.

> **Tip:** You can also apply a custom CSS globally under **Store Settings → Branding**.

---

## Themes

| Theme | Description | File |
|-------|-------------|------|
| **Cyberpunk** | Neon-soaked dystopia. Dark skies, cyan & magenta glow, glitch effects, sharp angles. | [cyberpunk.css](themes/cyberpunk.css) |
| **Flower Power** | Groovy 1960s psychedelia. Hot pinks, sunflower yellows, peace & love. | [flowerpower.css](themes/flowerpower.css) |
| **50s Diner** | Cherry red & chrome. Jukeboxes, milkshakes, and neon diner signs. | [50s-diner.css](themes/50s-diner.css) |
| **Arab Shawarma** | Warm saffron, terracotta, and arabesque geometry. The bazaar awaits. | [arab-shawarma.css](themes/arab-shawarma.css) |
| **Chinese New Year** | 恭喜发财! Red lanterns, golden dragons, and festive fireworks. | [chinese-new-year.css](themes/chinese-new-year.css) |
| **Antique Bookstore** | Aged parchment, cracked leather, and dust motes in afternoon light. | [antique-bookstore.css](themes/antique-bookstore.css) |
| **Alpine** | Crisp mountain air, fresh snowfields, pine forests, and cobalt skies. | [alpine.css](themes/alpine.css) |
| **Heavy Metal** | Black skies, blood steel, chrome razors. Turn it up to eleven. | [heavy-metal.css](themes/heavy-metal.css) |
| **The Matrix** | There is no spoon. Follow the white rabbit. | [matrix.css](themes/matrix.css) |
| **West Coast Indigenous Art** | Cedar red, raven black, and Pacific turquoise — inspired by Northwest Coast formline art traditions. | [west-coast-indigenous.css](themes/west-coast-indigenous.css) |

---

## Theme Details

### Cyberpunk
- **Colors:** Near-black void `#0a0a1f` with neon cyan `#00FFFF` and magenta `#FF00FF` accents
- **Font:** Orbitron (futuristic geometric), Share Tech Mono
- **Shape:** Zero border-radius — all sharp angles; buttons use a parallelogram clip-path
- **Animations:** Neon flicker on headings, pulsing glow on buttons, glitch effects, scanline overlay

### Flower Power
- **Colors:** Warm cream `#FFF8E6` with hot pink `#FF6B9D`, sunflower yellow `#FFD93D`, and groovy purple `#9B59B6`
- **Font:** Fredoka One, Pacifico
- **Shape:** Maximum roundness — everything is a pill or circle
- **Animations:** Rainbow-cycling borders, floating bounce on store name, cards tilt on hover, psychedelic progress bar

### 50s Diner
- **Colors:** Clean white with cherry red `#E8002D`, chrome silver, and mustard yellow `#FFD600`
- **Font:** Righteous, Fredericka the Great
- **Shape:** Rounded retro — medium radius with diner-counter curves
- **Animations:** Jukebox bounce on hover, neon-sign flicker on store name, chrome-shine on secondary buttons, 3D push-press on primary buttons

### Arab Shawarma
- **Colors:** Sand `#F8EDD0`, terracotta `#C1440E`, saffron gold `#D4AC0D`, dark mahogany header
- **Font:** Cairo (supports Arabic-inspired aesthetic), Amiri
- **Shape:** Architectural arches — card images have arch-top border-radius
- **Animations:** Lantern flicker on store name, gold shimmer on buttons, arch-glow pulse

### Chinese New Year
- **Colors:** Deep crimson background `#1A0000`, bright red `#CC0000`, pure gold `#FFD700`
- **Font:** Ma Shan Zheng, Noto Serif SC, ZCOOL XiaoWei
- **Shape:** Auspicious round shapes — larger border-radius for luck
- **Animations:** Dragon wave on store name, gold shimmer progress bar, celebration pulse on buttons, lantern sway

### Antique Bookstore
- **Colors:** Parchment `#F4E4C1`, aged paper `#F9F3E8`, deep brown `#5C3317`, antique gold `#B8860B`
- **Font:** Lora (serif), Playfair Display (italic headers), IM Fell English
- **Shape:** Near-square — minimal radius for manuscript aesthetic
- **Animations:** Candle flicker on store name, page-turn effect on card hover, sepia pulse on body, ink fade-in on cards

### Alpine
- **Colors:** Snow white `#F0F8FF` to sky blue `#E3F2FD`, mountain blue `#1565C0`, forest green `#2E7D32`
- **Font:** Nunito, Raleway
- **Shape:** Softly rounded — gentle peaks and valleys
- **Animations:** Frost-in fade on page load, mountain breath on cards, frosted-glass effect using backdrop-filter, peak glow on header

### Heavy Metal
- **Colors:** Pure black `#0A0A0A`, blood red `#8B0000`, chrome silver `#C0C0C0`
- **Font:** Metal Mania (distressed), Oswald, Bebas Neue
- **Shape:** Zero tolerance — all sharp metal edges; buttons use parallelogram clip-path
- **Animations:** Ember glow on headings, lightning-strike flicker, metal shake on card hover, chrome-reflect shimmer, 3D stamped-metal press on buttons

### The Matrix
- **Colors:** Pure black `#000000` with matrix green `#00FF41` on everything
- **Font:** Share Tech Mono, VT323 (retro terminal)
- **Shape:** Terminal-sharp — zero border-radius throughout
- **Animations:** Scanline overlay on body, green pulse on all green elements, glitch-horizontal on headings, cursor blink on focused inputs, flicker animation on body

### West Coast Indigenous Art
- **Colors:** Birch bark cream `#F5EFE0`, cedar red `#C63B2A`, Pacific turquoise `#3A9EA5`, deep navy `#1B2B4B`
- **Font:** Josefin Sans, Cinzel (elegant geometric), Libre Baskerville
- **Shape:** Organic ovoid forms inspired by formline art; cards have thick cedar-red top border
- **Animations:** Tide-in wave on cards, cedar glow pulse on buttons, raven wing on hover, dual-color progress bar (red to turquoise)

---

## Adding Sounds

CSS cannot play audio. To add sound effects matching your theme, include a small JavaScript snippet alongside your CSS — for example, using the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) to play tones on button clicks:

```javascript
// Example: play a click tone on any .btn click
document.addEventListener('click', (e) => {
  if (!e.target.closest('.btn')) return;
  const ctx = new (window.AudioContext || window.webkitAudioContext)();
  const o = ctx.createOscillator();
  const g = ctx.createGain();
  o.connect(g);
  g.connect(ctx.destination);
  o.frequency.value = 880; // adjust per theme
  g.gain.setValueAtTime(0.1, ctx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.1);
  o.start(ctx.currentTime);
  o.stop(ctx.currentTime + 0.1);
});
```

> BTCPay Server allows custom JavaScript injection via the **Embed** settings or via a self-hosted reverse proxy that injects scripts.

---

## Notes

- All themes import fonts from **Google Fonts** — ensure your BTCPay instance can reach `fonts.googleapis.com`, or self-host the fonts and update the `@import` URLs.
- Themes override BTCPay's `--btcpay-*` CSS custom properties, so they are forward-compatible with BTCPay updates as long as Anthropic maintains the same variable names.
- For dark-mode aware themes (Cyberpunk, Heavy Metal, The Matrix, Chinese New Year), users with a system dark-mode preference will already feel at home.
- These themes work on: Point of Sale (Keypad & Cart views), Crowdfund pages, and the public checkout flow.

---

## License

MIT — use freely, modify, share, and sell. Attribution appreciated but not required.
