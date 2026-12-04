# farm-turbo-agent-exe-

Repositório **público** que hospeda os instaladores (Releases) do **Farm Turbo Agent**.

- O código-fonte fica no repo **privado** `connect-repos/farm-turbo-agent`.
- Os instaladores (`*-setup.exe`, `.dmg`, `.AppImage`) e os metadados de atualização
  (`latest.yml`, `latest-mac.yml`, `latest-linux.yml`) são publicados **automaticamente** aqui
  pelo `electron-builder` ao rodar `npm run publish` no projeto.
- O app instalado lê os **Releases deste repo** para se auto-atualizar (`electron-updater`).
  Por ser público, o auto-update funciona sem token embutido no aplicativo.

> ⚠️ Não faça `git push` de binários aqui manualmente. Os arquivos chegam via Release,
> gerados pelo build. Esta pasta/README existe só para documentar o propósito do repositório.

## Releases

Veja a aba **Releases** deste repositório para baixar a versão mais recente.
