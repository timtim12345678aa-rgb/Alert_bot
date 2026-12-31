import asyncio
import os
import aiohttp
from aiogram import Bot

BOT_TOKEN = os.getenv("BOT_TOKEN")
CHANNEL_ID = int(os.getenv("CHANNEL_ID"))
ALERTS_TOKEN = os.getenv("ALERTS_TOKEN")

API_URL = "https://api.alerts.in.ua/v1/alerts/active.json"
TARGET_LOCATION = "Дніпровський район"

TEMPLATES = {
    "red": (
        "🔴Дніпровський район - Повітряна тривога!!!, червоний рівень небезпеки: Ракетна загроза!\n\n"
        "СУРЖИК ДНІПРА| НОВИНИ"
    ),
    "yellow": (
        "🟡Дніпровський район - Повітряна тривога!!!, жовтий рівень небезпеки: Дронова загроза \n\n"
        "СУРЖИК ДНІПРА| НОВИНИ"
    ),
    "clear": (
        "🟢Дніпровський район — відбій повітряної тривоги, на увазі !!!\n\n"
        "СУРЖИК ДНІПРА| НОВИНИ"
    ),
}

def map_status(alert_type: str | None) -> str | None:
    if not alert_type:
        return None
    val = alert_type.lower()
    if any(k in val for k in ("yellow", "drone", "uav", "бпла", "жовт")):
        return "yellow"
    return "red"

async def watch_alerts(bot: Bot) -> None:
    last_status: str | None = None

    async with aiohttp.ClientSession() as session:
        while True:
            try:
                headers = {"Authorization": f"Bearer {ALERTS_TOKEN}"}
                async with session.get(API_URL, headers=headers, timeout=10) as resp:
                    if resp.status == 200:
                        data = await resp.json()
                        alerts = data.get("alerts", [])

                        matched = [
                            item for item in alerts
                            if TARGET_LOCATION.lower() in str(item.get("location_title", "")).lower()
                        ]

                        if matched:
                            raw_type = matched[0].get("alert_type") or matched[0].get("type")
                            new_status = map_status(raw_type)

                            if new_status and new_status != last_status:
                                await bot.send_message(CHANNEL_ID, TEMPLATES[new_status])
                                last_status = new_status
                        else:
                            if last_status in ("red", "yellow"):
                                await bot.send_message(CHANNEL_ID, TEMPLATES["clear"])
                                last_status = "clear"
            except Exception as exc:
                print(f"Ошибка: {exc}")

            await asyncio.sleep(15)

async def main() -> None:
    bot = Bot(token=BOT_TOKEN)
    try:
        await watch_alerts(bot)
    finally:
        await bot.session.close()

if __name__ == "__main__":
    asyncio.run(main())
