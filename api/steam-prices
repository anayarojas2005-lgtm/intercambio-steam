// Devuelve el precio actual (en soles) de varios juegos de Steam.
// Uso: /api/steam-prices?ids=620,730,1245620
module.exports = async function handler(req, res) {
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET, OPTIONS');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type');

  if (req.method === 'OPTIONS') {
    return res.status(200).end();
  }

  const ids = String(req.query.ids || '')
    .split(',')
    .map((s) => s.trim())
    .filter((s) => /^\d+$/.test(s))
    .slice(0, 50);

  if (ids.length === 0) {
    return res.status(200).json({ prices: {} });
  }

  try {
    const steamUrl = `https://store.steampowered.com/api/appdetails?appids=${ids.join(',')}&cc=PE&filters=price_overview`;
    const response = await fetch(steamUrl, {
      headers: {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
        'Accept': 'application/json'
      }
    });

    if (!response.ok) {
      return res.status(response.status).json({ error: `Steam status ${response.status}` });
    }

    const data = await response.json();
    const prices = {};
    for (const id of ids) {
      const entry = data && data[id];
      const overview = entry && entry.success && entry.data && entry.data.price_overview;
      if (overview && typeof overview.final === 'number') {
        prices[id] = { final: overview.final, currency: overview.currency };
      }
    }

    res.setHeader('Cache-Control', 's-maxage=300, stale-while-revalidate');
    return res.status(200).json({ prices });
  } catch (error) {
    return res.status(500).json({ error: 'Error consultando Steam', details: error.message });
  }
};
