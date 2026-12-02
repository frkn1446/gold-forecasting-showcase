# Gold Probability Forecasting — project showcase

> **All rights reserved. No code, models or data are published.** This repository is a description only.
> **Not investment advice.** Nothing here is a trading signal or a recommendation.

![High-level architecture](gorseller/mimari.png)

## The problem

Retail gold investors in Turkey mostly follow the price of gram gold in Turkish lira, which mixes two moving parts: the global gold price and the lira exchange rate.
Most public "forecasts" are point predictions or buy/sell calls with no track record.
This project asks a narrower, testable question: **can we produce probabilities and risk bands that are honestly calibrated**, so that "60%" really happens about 60% of the time, and can we prove it without fooling ourselves?

## Scale (approximate, category level)

- **Data:** market prices; FX and interest rates; macro and positioning statistics; news and sentiment; intraday data.
- **Daily pipeline:** an automated 20-step sequential morning run (data refresh, feature build, risk bands, live shadow records, stale-data checks, panel), plus a light evening refresh.
- **Experiments:** an experiment ledger with more than 3,400 logged entries.
- **Models:** several families, from classical statistical models to gradient boosting, deep learning and pretrained time-series models; selection happens only through pre-registered rules.

## Validation philosophy

The main effort is not the models but the rules that keep the results honest:

- **Layered validation.** Development history, a separate held-out slice and live forward records are kept apart; a result must survive each layer in order.
- **Sealed exam.** The final historical slice is locked; every opening is logged and counts against a small fixed budget. Once seen, it is no longer treated as clean evidence.
- **Pre-registration.** Hypotheses, metrics and acceptance rules are written down before any result is seen, and are never edited afterwards (only dated addenda, written before results).
- **Multiple-comparison correction.** When many strategies are tried, the selection itself is tested for luck and overfitting, not just the winner.
- **Live shadow tracking.** Candidate models run every day in "shadow" mode; only forward, time-stamped records count towards acceptance.
- **Blind reproduction.** Live code is frozen and fingerprinted, so past live records can be reproduced and audited.
- **Stale-data protection.** If an input series stops updating, affected days are excluded from evidence and the panel greys out the affected probabilities.

## Engineering

- Every step ships with **unit tests and mutation tests** (deliberately broken versions must be caught by the tests).
- GPU used where it helps; CPU otherwise.
- A daily **health report** (pipeline steps, data freshness, evidence counters).
- A single-file, offline **daily panel**: price chart with risk bands, probabilities always shown next to the base rate, a forecast scorecard, and plain-language labels (proven / experimental / information / historical test). No buy/sell language.

![Illustrative panel (desktop)](gorseller/panel_ornek_masaustu.png)

*Illustrative screenshot with synthetic data and an old date; not a live forecast. Driver names are hidden.*

<img src="gorseller/panel_ornek_mobil.png" alt="Illustrative panel (mobile)" width="300">

## Results (honest, with context)

- **Historical test:** in a walk-forward historical test (2015–2024, over 2,400 trading days, before the sealed period) the primary probability model has an about **6% lower Brier score than the base rate**. That is a small edge, and it is not treated as proven. This period was also used during design, so the estimate may be optimistic. The metric measures forecast accuracy and calibration, not trading returns.
- **Model search:** a broad recent search found **no new candidate** that passed the pre-registered rules; it was closed rather than tuned further.
- **Live validation is ongoing.** Acceptance requires a long run of forward, on-time, non-stale live days; that count is still early. No live performance claim is made here.
- The risk bands are monitored for coverage; nothing beyond what has been measured is claimed.

## Türkçe (kısa)

**Amaç:** Gram altın (TL) için *dürüstçe kalibre edilmiş* olasılıklar ve risk bantları üretmek; kâr iddiası değil, ölçülebilir güvenilirlik.
**Yaklaşım:** katmanlı doğrulama, mühürlü sınav, ön-kayıt, çoklu karşılaştırma düzeltmesi, canlı gölge takibi, kör yeniden üretim, bayat veri koruması; her adımda test ve mutasyon testi.
**Sonuç:** ileriye yürüyen geçmiş testte (2015–2024) taban orana göre yaklaşık %6 Brier iyileşmesi; canlı doğrulama sürüyor, ölçülmemiş iddia yok. Bu dönem tasarım sırasında da kullanıldı; tahmin iyimser olabilir. Ölçü tahmin doğruluğu ve kalibrasyondur, işlem getirisi değildir.
**Not:** Tüm hakları saklıdır; kod, model ve veri yayımlanmaz. Yatırım tavsiyesi değildir.

---
© 2026 Furkan. All rights reserved. No license is granted.
