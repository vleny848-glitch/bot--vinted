"""Vérifie Vinted UNE fois et poste les bonnes affaires Nike Tech dans Discord (via webhook)."""

import http.cookiejar
import json
import os
import statistics
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
from pathlib import Path

# ================= RÉGLAGES =================
# Le lien webhook vient du secret GitHub "WEBHOOK_URL" (ne le colle JAMAIS ici).
WEBHOOK = os.getenv("WEBHOOK_URL", "")
DOMAIN = "fr"

# Tes recherches. max_price = prix maximum que tu acceptes de payer (en €).
SEARCHES = [
    {"name": "Nike Tech Fleece (veste)", "query": "nike tech fleece veste", "max_price": 70},
    {"name": "Nike Tech Fleece (jogging)", "query": "nike tech fleece jogging", "max_price": 60},
    {"name": "Nike Tech Fleece (ensemble)", "query": "nike tech fleece ensemble", "max_price": 110},
    {"name": "Nike Tech (général)", "query": "nike tech", "max_price": 70},
]

DISCOUNT = 0.30    # alerte si l'annonce est au moins 30 % moins chère que le prix médian
MIN_MARGIN = 15    # et si la marge estimée est d'au moins 15 €
EXCLUDE_WORDS = ["fake", "faux", "replica", "réplique", "copie", "enfant", "kids", "junior", "bébé"]
SEARCH_DELAY = 3   # secondes entre deux recherches

# ================= CODE (ne pas modifier) =================
BASE = f"https://www.vinted.{DOMAIN}"
SEEN_FILE = Path("seen.json")
HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
        "(KHTML, like Gecko) Chrome/124.0 Safari/537.36"
    ),
    "Accept": "application/json, text/plain, */*",
    "Accept-Language": "fr-FR,fr;q=0.9",
}

cookies = http.cookiejar.CookieJar()
opener = urllib.request.build_opener(urllib.request.HTTPCookieProcessor(cookies))


def http_get(url):
    req = urllib.request.Request(url, headers=HEADERS)
    with opener.open(req, timeout=25) as resp:
        return resp.read().decode("utf-8")


def refresh_session():
    cookies.clear()
    http_get(BASE)


def fetch_items(query, max_price):
    params = urllib.parse.urlencode(
        {
            "search_text": query,
            "order": "newest_first",
            "per_page": 96,
            "page": 1,
            "price_to": max_price,
        }
    )
    url = f"{BASE}/api/v2/catalog/items?{params}"
    for attempt in range(2):
        try:
            return json.loads(http_get(url)).get("items", [])
        except urllib.error.HTTPError as e:
            if e.code in (401, 403) and attempt == 0:
                refresh_session()
                continue
            raise
    return []


def parse_price(item):
    price = item.get("price")
    if isinstance(price, dict):
        price = price.get("amount")
    try:
        return float(price)
    except (TypeError, ValueError):
        return None


def send_discord(text):
    print(text)
    if not WEBHOOK or WEBHOOK.startswith("COLLE"):
        print("(WEBHOOK_URL absent : message non envoyé à Discord)")
        return
    data = json.dumps({"content": text[:2000]}).encode("utf-8")
    req = urllib.request.Request(
        WEBHOOK,
        data=data,
        headers={"Content-Type": "application/json", "User-Agent": "vinted-bot/1.0"},
        method="POST",
    )
    try:
        urllib.request.urlopen(req, timeout=20).read()
    except urllib.error.HTTPError as e:
        print("Erreur Discord :", e.code, e.read()[:200])
    except Exception as e:
        print("Erreur Discord :", e)


def is_excluded(title):
    t = (title or "").lower()
    return any(w in t for w in EXCLUDE_WORDS)


def main():
    first_run = not SEEN_FILE.exists()
    seen = {} if first_run else json.loads(SEEN_FILE.read_text(encoding="utf-8"))

    try:
        refresh_session()
    except Exception as e:
        print("Impossible d'ouvrir la page d'accueil de Vinted :", e)

    ok = 0
    summary = []
    for s in SEARCHES:
        try:
            items = fetch_items(s["query"], s["max_price"])
        except Exception as e:
            print(f"[{s['name']}] erreur : {e}")
            continue
        ok += 1

        items = [i for i in items if not is_excluded(i.get("title"))]
        prices = [p for p in (parse_price(i) for i in items) if p]
        if len(prices) < 8:
            print(f"[{s['name']}] pas assez d'annonces pour estimer le marché ({len(prices)}).")
            summary.append(f"- {s['name']} : {len(prices)} annonces (trop peu pour estimer)")
            continue

        median = statistics.median(prices)
        summary.append(f"- {s['name']} : {len(prices)} annonces, prix médian ~{median:.0f} €")

        for item in items:
            item_id = str(item.get("id"))
            if item_id in seen:
                continue
            seen[item_id] = int(time.time())
            if first_run:
                continue  # premier lancement : on mémorise sans alerter

            price = parse_price(item)
            if not price:
                continue
            margin = median - price
            if price <= median * (1 - DISCOUNT) and margin >= MIN_MARGIN:
                url = item.get("url") or f"{BASE}/items/{item_id}"
                if url.startswith("/"):
                    url = BASE + url
                send_discord(
                    f"🔥 BONNE AFFAIRE : {item.get('title')}\n"
                    f"Prix : {price:.0f} € (marché ~{median:.0f} €)\n"
                    f"Marge estimée : ~{margin:.0f} € (avant frais de port)\n"
                    f"Taille : {item.get('size_title', '?')} | État : {item.get('status', '?')}\n"
                    f"{url}"
                )
        time.sleep(SEARCH_DELAY)

    if ok == 0:
        print("Toutes les recherches ont échoué : Vinted bloque probablement GitHub (erreur 403).")
        sys.exit(1)

    # On garde seulement les 3000 annonces les plus récentes en mémoire.
    recent = dict(sorted(seen.items(), key=lambda kv: kv[1], reverse=True)[:3000])
    SEEN_FILE.write_text(json.dumps(recent), encoding="utf-8")

    if first_run:
        send_discord("✅ Bot Vinted démarré, ça fonctionne !\n" + "\n".join(summary))


main()
