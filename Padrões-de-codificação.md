## Padrões com nomes de arquivos
Arquivos relacionados a macro devem ter a extensão `.pm` apenas canacteres minusculos de a-z e numeros de 0-9, não utilizar qualquer acentuação ou caracteres especiais, o unico caracter especial a ser utilizado será o hífen (-) que é utilizado para representar os espaços entre as palavras.

## Padrão de nomeação de `sub`, `macro` e `automacro`
### Regras comuns
1. Podem ser nomeados utilizando os seguintes caracteres:
- Letras de A até Z maiúsculas ou minúsculas sem acentuação ou caracteres como ç ou ~
- Números de 0 a 9
- Underscore (_)
2. Devem utilizar o padrão camelcase:
- nomeDeUmaMacro

### Regras exclusivas da automacro
1. Nomes devem ser divididos em 2 parte, com uma terceira parte opcional para sinalizar que é para tratamento de erro
2. Cada parte do nome deve ser escrito com padrão camelcase e cada parte será separada por underscore (_)
3. As partes consistem em:

    3.1. Módulo: modulo a qual a macro pertence. exemplo: questEden

    3.2. Nome: nome da automacro que indique para que ela serve

    3.3. Erro(opcional): normalmente usado para quando a automacro vai tratar algum bug que pode ocorrer

## Padrões de estilo
### Espaçamento
Utilizamos 4 espaços em vez de `TAB`