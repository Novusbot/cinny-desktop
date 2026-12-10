# AGENTS.md — CinnyT Desktop

> Документ для AI-агентов и разработчиков, работающих с десктопной обёрткой CinnyT.
> Веб-часть проекта и её правила описаны в `../cinny/AGENTS.md`.

---

## 1. Контекст

- Это **Tauri 2**-обёртка (Rust) вокруг веб-клиента CinnyT.
- Веб-фронтенд — git submodule `cinny` $\rightarrow$ `https://github.com/Novusbot/cinny.git`.
- Владелец использует **и веб-версию, и десктопное приложение**. Десктоп — не второстепенная цель: любое изменение веб-клиента считается завершённым только после проверки в десктопе.

---

## 2. Где менять код

- UI/UX и логика чатов живут в веб-репозитории `../cinny` (ветка `dev`), **не** в `cinny-desktop/cinny`.
- Правки напрямую в submodule делать нельзя: они потеряются при следующем `git submodule update` / переключении коммита.
- Порядок: изменение в `../cinny` $\rightarrow$ тесты/гейт $\rightarrow$ коммит и пуш в `cinny/dev` $\rightarrow$ обновление submodule здесь $\rightarrow$ сборка десктопа.

---

## 3. Сборка

```bash
cd /Users/spikalov/Проекты/Matrix/cinny-desktop
npm run tauri dev       # dev-режим (веб + Tauri)
npm run tauri build     # production: .app + .dmg
```

Артефакты:
- `src-tauri/target/release/bundle/macos/CinnyT.app`
- `src-tauri/target/release/bundle/dmg/CinnyT_<version>_aarch64.dmg`

Только `.app` (быстрая проверка без установщика):
```bash
npm run tauri build -- --bundles app
```

`npm run tauri` копирует `config.json` этого репозитория в `cinny/config.json`. Из-за этого submodule выглядит грязным — это ожидаемо, не коммить `cinny/config.json` в веб-репозиторий.

---

## 4. Обновление веб-фронтенда в десктопе

Десктоп собирается из **запиненного коммита submodule**, а не из последнего `dev` веб-репозитория. После пуша в `cinny/dev`:

```bash
cd /Users/spikalov/Проекты/Matrix/cinny-desktop
git -C cinny fetch origin dev
git -C cinny checkout <commit-или-тег>
npm run tauri build
git add cinny
git commit -m "chore: обновить submodule cinny"
```

Для релиза пинь submodule на тег `vX.Y.Z-tg.N`, для промежуточной проверки — на нужный коммит `dev`.

---

## 5. Если упал `bundle_dmg.sh`

- `.app` к этому моменту уже собран — на работу приложения ошибка не влияет, можно запускать его напрямую.
- Чаще всего остался смонтированный временный образ от предыдущей попытки:

```bash
hdiutil info | grep -Ei 'Cinny|dmg\.'
diskutil eject /Volumes/dmg.XXXXXX
rm -f src-tauri/target/release/bundle/macos/rw.*.dmg
npm run tauri build
```

- Предупреждение `STATIC_VCRUNTIME is deprecated` относится к Windows и на macOS не влияет.

---

## 6. Версии и релиз

Версия веб-фронтенда определяет версию десктопа. Канонический способ обновить всё разом:

```bash
cd /Users/spikalov/Проекты/Matrix/cinny-desktop
npm run bump 5.0.2
```

Скрипт обновляет:
- `package.json` и `package-lock.json`;
- `src-tauri/Cargo.toml` и `Cargo.lock`;
- `src-tauri/tauri.conf.json`;
- переключает submodule `cinny` на последний тег.

Версия должна совпадать с `cinny/package.json`. Проверить расхождения:

```bash
grep '"version"' package.json src-tauri/tauri.conf.json
grep '^version' src-tauri/Cargo.toml
git -C cinny describe --tags --exact-match 2>/dev/null || git -C cinny rev-parse --short HEAD
```

Definition of Done для изменений, затрагивающих веб-клиент:
- [ ] `./scripts/check-fork.sh` в `../cinny` проходит.
- [ ] Изменение проверено в веб-версии.
- [ ] Изменение запушено в `cinny/dev`.
- [ ] Submodule в `cinny-desktop` обновлён на этот коммит/тег.
- [ ] `npm run tauri build` успешен, `.app` и `.dmg` собраны.
- [ ] Изменение проверено в запущенном десктопном приложении.
