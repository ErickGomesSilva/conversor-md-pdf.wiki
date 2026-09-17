# Opções e configurações

As configurações são definidas antes da conversão e aplicadas ao PDF gerado.

## Papel

| Opção | Uso indicado |
| --- | --- |
| **A4** | Padrão brasileiro e internacional |
| **Letter** | Documentos destinados ao padrão norte-americano |

## Margens

| Opção | Efeito |
| --- | --- |
| **Compacta** | Mais conteúdo em cada página |
| **Normal** | Equilíbrio entre leitura e aproveitamento do espaço |
| **Ampla** | Mais espaço em torno do conteúdo |

## Numeração de páginas

Quando ativada, adiciona ao rodapé:

- Nome do documento
- Página atual
- Total de páginas

## Sumário com os títulos do documento

Ativado por padrão. A aplicação coleta títulos dos níveis abaixo:

```markdown
# Título principal
## Seção
### Subseção
```

O PDF recebe uma página de **Sumário** antes do conteúdo. Cada item é um link interno clicável para sua respectiva seção.

Títulos repetidos continuam funcionando: a aplicação cria âncoras distintas automaticamente.

Os níveis `####`, `#####` e `######` permanecem no conteúdo, mas não entram no sumário para que ele se mantenha legível.

## Tamanho da fonte

O controle deslizante vai de **50% a 100%**:

- **100%**: formatação padrão
- **75%**: conteúdo mais compacto
- **50%**: menor tamanho disponível

O ajuste é proporcional: corpo do texto, títulos, tabelas, blocos de código, rótulos e sumário são redimensionados juntos. A numeração no rodapé permanece fixa para preservar a legibilidade.

## Vários arquivos

### Um PDF para cada arquivo

Gera e baixa um PDF individual para cada arquivo da fila.

### Um único PDF com todos

Monta um só documento. Ao ativar esta opção, ficam disponíveis:

- **Cada arquivo começa em uma nova página**: evita que o conteúdo de arquivos diferentes compartilhe a mesma página.
- **Mostrar o nome de cada arquivo**: adiciona o nome do arquivo antes de seu conteúdo.
- **Nome do PDF unificado**: define o nome do download final.

O sumário, se ativado, reúne os títulos de todos os arquivos do PDF unificado na ordem da fila.
