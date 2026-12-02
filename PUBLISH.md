# Как выложить этот репозиторий на GitHub

Репозиторий уже собран: `C:\Games\gta\publish\victory-amd-xen` (исходники, `LICENSE`,
`README.ru.md` с источниками, `THIRD-PARTY.md`). Ниже — три способа, от автоматического
к ручному.

## 1. Через git и gh (нужна авторизация в твоей учётке)

```powershell
winget install --id Git.Git -e
winget install --id GitHub.cli -e
gh auth login            # браузер или device code, вход в свою учётку

cd C:\Games\gta\publish\victory-amd-xen
git init
git add .
git commit -m "VIctory-AMD XEN: сборка с перенесёнными правками и своими изменениями"
git branch -M main
gh repo create victory-amd-xen --public --source . --push
```

Релиз с готовой портативной сборкой (архив лежит на рабочем столе):

```powershell
gh release create v1.0.0 "C:\Users\Егор\Desktop\VIctory-AMD-XEN-portable-2026-12-02.zip" `
  --title "VIctory-AMD XEN 1.0.0" `
  --notes "Портативная сборка: распакуй, положи рядом папку игры, запусти PLAY.cmd. Файлов игры в архиве нет."
```

## 2. Через сайт GitHub, без установки программ

1. Создать пустой репозиторий `victory-amd-xen` (Public).
2. На странице репозитория «Add file → Upload files» и перетащить содержимое папки
   `C:\Games\gta\publish\victory-amd-xen` (не саму папку).
3. «Releases → Draft a new release», тег `v1.0.0`, приложить архив с рабочего стола.

## 3. Через API с токеном (если git ставить не хочется)

Нужен personal access token с правом `repo` (Settings → Developer settings → Tokens).
Токен вставлять в переменную окружения, не в файлы:

```powershell
$env:GH_TOKEN = '<токен>'
# создать репозиторий и залить содержимое — проще всего все же через git/gh (способ 1)
```

## Что важно перед публикацией

- Лицензия GPL-3.0-or-later: публикуя бинарник, публикуй и исходники — они уже в этой
  папке. Файлы игры не выкладывать.
- В архиве лежат DLL AMD FidelityFX (MIT) и Microsoft Agility SDK — их можно
  распространять, лицензии указаны в `THIRD-PARTY.md`.
- Не заливать `target/`, кэши и личные сохранения — `.gitignore` уже это исключает.
- В `README.ru.md` перечислены источники и то, что сделано здесь; если что-то переносил
  из другого форка позже — допиши строку в таблицу.
