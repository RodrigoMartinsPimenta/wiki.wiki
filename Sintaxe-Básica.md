# A sintaxe básica do Markdown
isto vai fazer um titule de nível 1...

## Titulo de nível 2
usando dois # criamos um titulo de nível 2

até um máximo de nível 6 (######)

## Parágrafos

um linha 
outra linha
uma terceira linha 

uma quarta linha, separada com um linha em branco das anteriores 

## Listas 

As listas são criadas utilizando +. -,*

+ item 1
* item 2
+ item 3
- item 4




Na pratica utilizam-se símbolos diferentes par níveis diferente

* item 1 
  + subitem 1.1
  + subitem 1.1
     - subitem 1.2.1
  + subitem 1.3
* item 2


### listas numeradas 

1. batatas
2. bolos 
3. alfaces

1. polvo
1. choco
1. lulas

para criar subnível 

1. item 1
   1. item 1.1
   2. item 1.2
2. item 2

## Realces 

_itálico_ pode ser obtido metendo a palavra / frase pretendida entre um _ no inicio e outro _ no fim, utilizando 
ou um * no inicio e outro * no fim (_isto é itálico_, e *isto também*)

**NEGRITO** isto aparece a **negrito** porque está com dois ** no inicio e outros dois ** no fim 

~~texto rasurado~~ está rasurado porque está com dois ~~ no inicio e outros dois ~~ no fim 

``texto de espaçamento fixo`` consegue-se metendo dois `` no inicio e dois `` no fim

## Links 

Para criar links 

* Link para um site: [Github](https://github.com)
* Link para uma secção na mesma página: [Voltar ao inicio](#a-sintaxe-básica-do-markdown)
* Link para um ficheiro no repositório: [README](../blob/main/README.md)
* Link para outra página do wiki: [página da sintaxe extendida](Sintaxe-Extendida)

Utilizando links de referencia:

[github]: http://github.com
[google]: http://google.com
[ualg]: http://ualg.pt

Podem utilizar o [site do Google][google] para obter informação sobre a [Ualg][ualg] e o [github].

## Imagens 

Inserir uma imagem é como um link, mas precedido de um ponto de exclamação !


![markdown](https://github.com/RodrigoMartinsPimenta/wiki/assets/138775691/6e526d5c-41d0-4613-8b61-b44e709f3eb1)

## Código

Para inserir código numa linha mete-se o código entre `print("HELLO WORLD")`...

Para inserir blocos de código mete-se entre ``` (três)

``` Python
if __name__ == `__main__`;
    print("Hello World!") 
```

## Citação de um texto 

para "citar" um texto deve-se iniciar a linha com >

> era uma vez ..
> um turma de TI
> que queria um intervalo
>
> deixei uma linha em branco
> antes desta