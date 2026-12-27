# fc27-sniper"""جامع أسعار FC 27 (console) من futmcp. يحفظ الرد الخام كما هو، بدون أي بيانات مصطنعة."""
import json, sys, urllib.request
from datetime import datetime, timezone
from pathlib import Path

# غيّر التقييم هنا لمراقبة فئة أخرى من البطاقات
RATING = 88
URL = ("https://futmcp.com/v1/items"
       f"?rating_min={RATING}&rating_max={RATING}"
       "&price_platform=console&price_min=1&sort=price_asc&limit=30")

def main():
    req = urllib.request.Request(URL, headers={"User-Agent": "fc27-sniper-research/0.1"})
    try:
        with urllib.request.urlopen(req, timeout=30) as res:
            data = json.load(res)
    except Exception as e:
        print(f"فشل جلب البيانات: {e}")
        sys.exit(1)  # يظهر الفشل باللون الأحمر في GitHub

    now = datetime.now(timezone.utc)
    folder = Path("data")
    folder.mkdir(exist_ok=True)
    row = {"time": now.isoformat(), "url": URL, "response": data}
    with open(folder / f"{now:%Y-%m-%d}.jsonl", "a", encoding="utf-8") as f:
        f.write(json.dumps(row, ensure_ascii=False) + "\n")
    print("تم الحفظ:", json.dumps(data, ensure_ascii=False)[:1500])

if __name__ == "__main__":
    main()
