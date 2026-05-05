[Uploading inwi_recrutement_jihane_oujda_final.html…]()
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700;800&family=Inter:wght@400;500&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: 'Inter', sans-serif; background: #f5f0ff; color: #1a1a1a; min-height: 100vh; }
  .hero {
    background: linear-gradient(135deg, #6B21A8 0%, #4C1D95 60%, #3b0f7a 100%);
    color: white; padding: 56px 24px 80px; text-align: center;
    position: relative; overflow: hidden;
  }
  .hero::before { content: ''; position: absolute; top: -50px; right: -50px; width: 220px; height: 220px; border-radius: 50%; background: rgba(255,255,255,0.06); }
  .hero::after { content: ''; position: absolute; bottom: -70px; left: -30px; width: 260px; height: 260px; border-radius: 50%; background: rgba(255,255,255,0.04); }
  .logo-badge { display: inline-flex; align-items: center; gap: 8px; background: white; color: #6B21A8; padding: 8px 22px; border-radius: 40px; font-family: 'Sora', sans-serif; font-weight: 800; font-size: 22px; letter-spacing: 3px; margin-bottom: 26px; box-shadow: 0 4px 20px rgba(0,0,0,0.25); }
  .logo-dot { width: 9px; height: 9px; background: #6B21A8; border-radius: 50%; }
  h1 { font-family: 'Sora', sans-serif; font-size: clamp(24px, 5vw, 40px); font-weight: 800; line-height: 1.2; margin-bottom: 14px; }
  h1 span { color: #E9D5FF; }
  .hero-sub { font-size: 16px; opacity: 0.88; max-width: 400px; margin: 0 auto 14px; line-height: 1.6; }
  .ville-badge { display: inline-flex; align-items: center; gap: 6px; background: rgba(255,255,255,0.15); border: 1px solid rgba(255,255,255,0.3); color: white; padding: 7px 18px; border-radius: 20px; font-size: 13px; font-weight: 600; margin-top: 6px; }
  .profile-card { background: white; border-radius: 20px; padding: 26px 22px; margin: -36px auto 22px; max-width: 540px; box-shadow: 0 8px 32px rgba(107,33,168,0.15); display: flex; align-items: center; gap: 16px; position: relative; z-index: 10; }
  .avatar { width: 62px; height: 62px; border-radius: 50%; background: linear-gradient(135deg, #6B21A8, #a855f7); display: flex; align-items: center; justify-content: center; font-family: 'Sora', sans-serif; font-size: 21px; font-weight: 800; color: white; flex-shrink: 0; box-shadow: 0 4px 14px rgba(107,33,168,0.4); }
  .profile-info h2 { font-family: 'Sora', sans-serif; font-size: 17px; font-weight: 700; color: #1a1a1a; margin-bottom: 3px; }
  .profile-info .role { font-size: 13px; color: #6B21A8; font-weight: 600; }
  .profile-info .loc { font-size: 12px; color: #888; margin-top: 3px; }
  .section { padding: 0 20px 26px; max-width: 560px; margin: 0 auto; }
  .section-title { font-family: 'Sora', sans-serif; font-size: 13px; font-weight: 700; color: #6B21A8; text-transform: uppercase; letter-spacing: 1.2px; margin-bottom: 14px; display: flex; align-items: center; gap: 8px; }
  .section-title::after { content: ''; flex: 1; height: 1px; background: #e9d5ff; }
  .avantages { display: grid; grid-template-columns: 1fr 1fr; gap: 11px; }
  .avantage-card { background: white; border-radius: 14px; padding: 15px 13px; border: 1.5px solid #ede9fe; transition: border-color 0.2s; }
  .avantage-card:hover { border-color: #6B21A8; }
  .avantage-icon { font-size: 20px; margin-bottom: 7px; display: block; }
  .avantage-card h3 { font-family: 'Sora', sans-serif; font-size: 12px; font-weight: 700; color: #1a1a1a; margin-bottom: 3px; }
  .avantage-card p { font-size: 11px; color: #777; line-height: 1.5; }
  .profil-list { background: white; border-radius: 14px; padding: 16px; border: 1.5px solid #ede9fe; }
  .profil-item { display: flex; align-items: flex-start; gap: 10px; padding: 9px 0; border-bottom: 1px solid #f5f0ff; }
  .profil-item:last-child { border-bottom: none; }
  .check { width: 20px; height: 20px; background: #6B21A8; border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0; margin-top: 2px; }
  .check::after { content: ''; width: 5px; height: 9px; border: 2px solid white; border-top: none; border-left: none; transform: rotate(45deg) translateY(-1px); }
  .profil-item span { font-size: 13px; color: #333; line-height: 1.5; }
  .cta-section { padding: 0 20px 40px; max-width: 560px; margin: 0 auto; text-align: center; }
  .cta-text { font-size: 14px; color: #555; margin-bottom: 20px; line-height: 1.6; }
  .btn-whatsapp { display: inline-flex; align-items: center; justify-content: center; gap: 11px; background: #25D366; color: white; text-decoration: none; padding: 17px 32px; border-radius: 50px; font-family: 'Sora', sans-serif; font-size: 16px; font-weight: 700; box-shadow: 0 6px 24px rgba(37,211,102,0.4); transition: transform 0.2s, box-shadow 0.2s; width: 100%; max-width: 340px; position: relative; overflow: hidden; }
  .btn-whatsapp:hover { transform: translateY(-2px); box-shadow: 0 10px 32px rgba(37,211,102,0.5); }
  .btn-whatsapp:active { transform: scale(0.97); }
  .pulse { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 100%; height: 100%; border-radius: 50px; background: rgba(255,255,255,0.15); animation: pulse 2s infinite; }
  @keyframes pulse { 0%, 100% { opacity: 0; transform: translate(-50%,-50%) scale(1); } 50% { opacity: 1; transform: translate(-50%,-50%) scale(1.05); } }
  .wa-icon { width: 26px; height: 26px; flex-shrink: 0; }
  .note { font-size: 12px; color: #999; margin-top: 12px; }
  .footer { background: #3b0f7a; color: rgba(255,255,255,0.5); text-align: center; padding: 20px; font-size: 12px; }
  .footer strong { color: white; }
</style>
</head>
<body>

<div class="hero">
  <div class="logo-badge"><span class="logo-dot"></span>inwi<span class="logo-dot"></span></div>
  <h1>Rejoignez notre équipe<br><span>Fibre Optique</span> 🚀</h1>
  <p class="hero-sub">Opportunité de carrière en vente — commissions attractives, équipe dynamique</p>
  <span class="ville-badge">📍 Oujda &nbsp;·&nbsp; Internet Fibre &nbsp;·&nbsp; inwi Money</span>
</div>

<div class="profile-card">
  <div class="avatar">JA</div>
  <div class="profile-info">
    <h2>Jihane Alaoui</h2>
    <p class="role">🏆 Chef d'Équipe Commerciale · inwi Fibre</p>
    <p class="loc">📍 Oujda, Oriental · Recrutement actif</p>
  </div>
</div>

<div class="section">
  <div class="section-title">Ce que nous offrons</div>
  <div class="avantages">
    <div class="avantage-card"><span class="avantage-icon">💰</span><h3>Salaire fixe + Commission</h3><p>Revenus évolutifs selon vos performances</p></div>
    <div class="avantage-card"><span class="avantage-icon">📈</span><h3>Évolution rapide</h3><p>Chef d'équipe possible en quelques mois</p></div>
    <div class="avantage-card"><span class="avantage-icon">🎓</span><h3>Formation complète</h3><p>Produits, vente et outils inwi fournis</p></div>
    <div class="avantage-card"><span class="avantage-icon">🤝</span><h3>Ambiance top</h3><p>Équipe soudée à Oujda, management bienveillant</p></div>
  </div>
</div>

<div class="section">
  <div class="section-title">Profil recherché</div>
  <div class="profil-list">
    <div class="profil-item"><div class="check"></div><span>Bonne présentation et sens du contact</span></div>
    <div class="profil-item"><div class="check"></div><span>Motivé(e), dynamique, orienté(e) résultats</span></div>
    <div class="profil-item"><div class="check"></div><span>Expérience en vente est un plus (pas obligatoire)</span></div>
    <div class="profil-item"><div class="check"></div><span>Disponible immédiatement ou sous peu</span></div>
    <div class="profil-item"><div class="check"></div><span>Basé(e) à Oujda ou région Oriental</span></div>
  </div>
</div>

<div class="cta-section">
  <p class="cta-text">Intéressé(e) ? Contactez-moi directement sur <strong>WhatsApp</strong> — je vous réponds rapidement !</p>
  <a href="https://wa.me/212700050653?text=Bonjour%20Jihane%2C%20j%27ai%20vu%20votre%20annonce%20pour%20rejoindre%20l%27%C3%A9quipe%20inwi%20Fibre%20%C3%A0%20Oujda%2C%20je%20suis%20int%C3%A9ress%C3%A9(e)%20%F0%9F%99%8F" class="btn-whatsapp" target="_blank">
    <div class="pulse"></div>
    <svg class="wa-icon" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path fill="white" d="M16 3C9.373 3 4 8.373 4 15c0 2.385.668 4.61 1.82 6.5L4 29l7.74-1.787A11.94 11.94 0 0016 28c6.627 0 12-5.373 12-12S22.627 3 16 3zm0 21.9a9.9 9.9 0 01-5.01-1.36l-.36-.21-3.73.862.9-3.64-.24-.38A9.9 9.9 0 016.1 15c0-5.46 4.44-9.9 9.9-9.9S25.9 9.54 25.9 15s-4.44 9.9-9.9 9.9zm5.44-7.4c-.3-.15-1.77-.87-2.04-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.95 1.17-.17.2-.35.22-.65.07-.3-.15-1.26-.46-2.4-1.47-.89-.79-1.49-1.76-1.66-2.06-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.67-1.6-.91-2.19-.24-.58-.49-.5-.67-.5-.17 0-.37-.02-.57-.02s-.52.07-.8.37c-.27.3-1.04 1.02-1.04 2.48s1.07 2.88 1.22 3.08c.15.2 2.1 3.2 5.09 4.49.71.31 1.27.49 1.7.63.72.23 1.37.2 1.88.12.57-.09 1.77-.72 2.02-1.42.25-.7.25-1.3.17-1.42-.07-.12-.27-.2-.57-.35z"/>
    </svg>
    Contacter Jihane sur WhatsApp
  </a>
  <p class="note">⚡ Réponse rapide · Poste basé à Oujda 📍</p>
</div>

<div class="footer">
  Page de recrutement · <strong>Jihane Alaoui</strong> · Chef d'Équipe inwi Fibre · Oujda<br>
  <span style="font-size:11px;margin-top:4px;display:block;">Partagez cette page avec vos proches 📲</span>
</div>

</body>
</html>
