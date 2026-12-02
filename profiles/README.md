# Perfis online do SaveVault

`profiles.json` é baixado pelo app (Android e PC) uma vez por dia, de:

https://raw.githubusercontent.com/gameplay9998/SaveVault/main/profiles/profiles.json

A URL pode ser trocada em **Configurações → Perfis online**. Para adicionar um jogo ou emulador, edite o JSON e faça commit. O app recebe a mudança na próxima atualização, sem precisar de versão nova.

- `android`: `name`, `hint`, `paths` (relativos a `/storage/emulated/0`), `packages`, `filter` (opcional), `category` (`EMULATOR` ou `ANDROID`).
- `pc`: `name`, `kind` (`GAME` ou `EMULATOR`), `paths` com `{APPDATA}`, `{LOCALAPPDATA}`, `{LOCALLOW}`, `{HOME}`, `{DOCS}`, `{SAVEDGAMES}` ou `{STEAM}`, `process` (.exe), `androidEmulator` (nome do emulador equivalente no celular) e `note`.

Perfis com o mesmo nome de um perfil embutido só **acrescentam** pastas e pacotes.

Uma cópia do arquivo vai dentro do app (`app/src/main/assets/profiles.json`) para funcionar offline.
