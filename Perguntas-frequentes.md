# Perguntas frequentes

## A aplicação envia meus arquivos para a internet?

Não. O servidor e a conversão são executados localmente no computador. O PDF é renderizado pelo Chrome ou Edge instalado na máquina.

## Quais extensões são aceitas?

`.md`, `.markdown` e `.txt`.

## Qual é o limite de arquivos?

Até 50 arquivos por conversão e até 12 MB por arquivo.

## Posso converter todos os arquivos em um único PDF?

Sim. Na seção **Vários arquivos**, escolha **Um único PDF com todos**. Reordene a fila caso necessário.

## O sumário mostra todos os títulos?

Ele inclui títulos Markdown dos níveis `#`, `##` e `###`. Os itens funcionam como links internos no PDF.

## Como removo o sumário?

Desmarque **Sumário com os títulos do documento** antes de converter.

## Como o PDF fica menor?

Use o controle de **Tamanho da fonte**. O mínimo é 50% da fonte padrão. Margens compactas também permitem mais conteúdo por página, embora não reduzam o tamanho dos caracteres.

## O servidor não inicia

Confirme que:

1. O Node.js está instalado: execute `node --version`.
2. As dependências foram instaladas: execute `npm install` na pasta do projeto.
3. A porta 3847 não está sendo usada por outro processo.

## Recebo a mensagem de que Chrome ou Edge não foi encontrado

Instale o Google Chrome ou Microsoft Edge. Se o navegador estiver em um caminho não convencional, defina a variável de ambiente `CHROME_PATH` com o caminho completo do executável.

Exemplo no PowerShell:

```powershell
$env:CHROME_PATH = "C:\Caminho\Para\chrome.exe"
npm start
```

## Posso fechar a janela do terminal?

Não enquanto estiver usando a aplicação. Fechar a janela encerra o servidor local. Para voltar a usar o conversor, abra novamente o atalho ou execute `npm start`.
