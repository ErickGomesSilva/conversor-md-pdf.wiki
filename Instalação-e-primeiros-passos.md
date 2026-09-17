# Instalação e primeiros passos

## Pré-requisitos

Instale os componentes abaixo antes de executar a aplicação:

- [Node.js](https://nodejs.org/) versão 18 ou superior
- Google Chrome ou Microsoft Edge

O navegador é necessário porque é ele que renderiza o documento e cria o PDF.

## Instalar pelo Git

No PowerShell, execute:

```powershell
git clone https://github.com/ErickGomesSilva/conversor-md-pdf.git
cd conversor-md-pdf
npm install
npm start
```

Abra [http://localhost:3847](http://localhost:3847) no navegador.

## Executar novamente

Depois da primeira instalação:

```powershell
cd "caminho\para\conversor-md-pdf"
npm start
```

## Atalho no Windows

O arquivo `iniciar.bat`:

1. Instala as dependências se ainda não existirem.
2. Inicia o servidor local.
3. Abre automaticamente o navegador em `http://localhost:3847`.

Para criar um atalho, clique com o botão direito em `iniciar.bat`, selecione **Mostrar mais opções** se necessário e depois **Enviar para > Área de trabalho (criar atalho)**.

Ao abrir pelo atalho, mantenha a janela do terminal aberta enquanto estiver usando a aplicação. Fechá-la encerra o servidor.

## Próximo passo

Veja [Como usar](Como-usar).
