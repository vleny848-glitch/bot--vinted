# bot--vinted
"""Vérifie Vinted UNE fois et poste les nouvelles annonces dans Discord via un webhook."""
import http.cookiejar
import json
import os
import urllib.parse
import urllib.request
from pathlib import Path

WEBHOOK = os.getenv("WEBHOOK_URL") or "COLLE_TON_LIEN_WEBHOOK_ICI"
DOMAIN = "fr"
MAX_PRICE = None  # ex : 40 pour 40 € maximum
SEARCHES = [
    "ralph lauren gilet",
    "ralph lauren pull",
    "polo ralph lauren pull",
    "ralph lauren cardigan",
    "ralph lauren sweat",
    "ralph lauren running",
]

BASE = f"https://www.vinted.{DOMAIN}"
SEEN = Path("seen.json")
UA = (
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
    "(KHTML, like Gecko) Chrome/124.0 Safari/537.36"
)

opener = urllib.request.build_opener(
    urllib.request.HTTPCookieProcessor(http.cookiejar.CookieJar())
)
opener.addheaders = [("User-Agent", UA), ("Accept-Language", "fr-FR,fr;q=0.9")]


def search(query):
    params = {"search_text": query, "order": "newest_first", "per_page": 30}
    if MAX_PRICE:
        params["price_to"] = MAX_PRICE
    url = f"{BASE}/api/v2/catalog/items?{urllib.parse.urlencode(params)}"
    with opener.open(url, timeout=20) as r:
        return json.load(r).get("items", [])


def price_of(item):
    p = item.get("price")
    return float(p.get("amount", 0)) if isinstance(p, dict) else float(p or 0)


def embed(item):
    fields = [{"name": "Prix", "value": f"{price_of(item):.2f} €", "inline": True}]
    if item.get("size_title"):
        fields.append({"name": "Taille", "value": item["size_title"], "inline": True})
    if item.get("brand_title"):
        fields.append({"name": "Marque", "value": item["brand_title"], "inline": True})
    e = {
        "title": item.get("title", "Annonce")[:250],
        "url": item.get("url") or f"{BASE}/items/{item['id']}",
        "color": 0x09B1BA,
        "fields": fields,
    }
    photo = item.get("photo") or {}
    if photo.get("url"):
        e["image"] = {"url": photo["url"]}
    return e


def post(content, embeds):
    data = json.dumps({"content": content, "embeds": embeds}).encode()
    req = urllib.request.Request(
        WEBHOOK, data=data, headers={"Content-Type": "application/json", "User-Agent": UA}
    )
    urllib.request.urlopen(req, timeout=20).read()


def main():
    if "COLLE_TON_LIEN" in WEBHOOK:
        raise SystemExit("Colle ton lien webhook Discord en haut du fichier.")
    opener.open(BASE, timeout=20).read()  # récupère le cookie de session
    seen = json.loads(SEEN.read_text()) if SEEN.exists() else {}
    total = 0
    for q in SEARCHES:
        try:
            items = search(q)
        except Exception as ex:
            print(f"{q} : erreur ({ex})")
            continue
        old = set(seen.get(q, []))
        new = [i for i in items if i["id"] not in old]
        if q not in seen:  # première fois : on montre seulement les 5 plus récentes
            new = new[:5]
        new = new[:10]
        if new:
            post(f"🔔 **{q}**", [embed(i) for i in new])
            total += len(new)
        seen[q] = list({i["id"] for i in items} | old)[-300:]
    SEEN.write_text(json.dumps(seen))
    print(f"Terminé : {total} annonce(s) envoyée(s).")


if __name__ == "__main__":
    main()
