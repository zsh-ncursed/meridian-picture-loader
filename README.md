# meridian-picture-loader

AUR-пакет [meridian-picture-loader](https://aur.archlinux.org/packages/meridian-picture-loader) —
вспомогательный бинарник проекта `hexmoss-dev/meridian`, который декодирует картинки
вне процесса для Meridian-приложений (в частности, обложки фильмов в `movo`).

## Автообновление (CI/CD)

`.github/workflows/aur.yml` каждый час опрашивает crates.io (+ ручной запуск через
`workflow_dispatch`) и при новой версии крейта:

1. поднимает `pkgver`, обновляет `sha256sums` (updpkgsums), генерирует `.SRCINFO`;
2. собирает пакет в контейнере `archlinux:base-devel` и install-тестирует (`pacman -U`);
3. коммитит обновлённые `PKGBUILD` и `.SRCINFO` обратно в этот репозиторий;
4. пушит их в AUR-пакет `meridian-picture-loader`.

## Требуется (secrets)

- `AUR_SSH_KEY` — приватный SSH-ключ, публичная часть которого добавлена в AUR-аккаунт
  для пуша этого пакета.

## Установка

```
yay -S meridian-picture-loader
```
