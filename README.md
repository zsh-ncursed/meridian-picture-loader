# meridian-picture-loader

AUR-пакеты [meridian-picture-loader](https://aur.archlinux.org/packages/meridian-picture-loader)
и [meridian-picture-loader-bin](https://aur.archlinux.org/packages/meridian-picture-loader-bin) —
вспомогательный бинарник проекта `hexmoss-dev/meridian`, который декодирует картинки
вне процесса для Meridian-приложений (в частности, обложки фильмов в `movo`).

`-bin`-вариант не компилируется на машине пользователя: он скачивает уже собранный
CI-артефакт из GitHub release. `movo-bin` зависит именно от него.

## Автообновление (CI/CD)

`.github/workflows/aur.yml` каждый час опрашивает crates.io (+ ручной запуск через
`workflow_dispatch`) и при новой версии крейта:

1. поднимает `pkgver`, обновляет `sha256sums` (updpkgsums), генерирует `.SRCINFO`;
2. собирает пакет в контейнере `archlinux:base-devel` и install-тестирует (`pacman -U`);
3. загружает уже собранный `.pkg.tar.zst` в GitHub release `v$pkgver`
   (`github.com/zsh-ncursed/meridian-picture-loader/releases`);
4. обновляет обёртку `meridian-picture-loader-bin/` (`pkgver` + sha256 артефакта,
   `.SRCINFO`) — чтобы она указывала на новый release;
5. коммитит оба обновлённых набора `PKGBUILD`/`.SRCINFO` обратно в этот репозиторий;
6. пушит их в оба AUR-пакета (`meridian-picture-loader` и `meridian-picture-loader-bin`).

Ручной запуск: **Actions → Update AUR meridian-picture-loader → Run workflow**.
Для пересборки текущей версии (удалён/пересоздан release) — пометить `force: true`.

## Требуется (secrets)

- `AUR_SSH_KEY` — приватный SSH-ключ, публичная часть которого добавлена в AUR-аккаунт
  для пуша этого пакета.

## Установка

```
yay -S meridian-picture-loader
```
