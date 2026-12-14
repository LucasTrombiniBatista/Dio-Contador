# Contador — exceção na prática

Exercício do bootcamp **Java Básico da DIO** para praticar exceção customizada e fluxo de controle.

O programa lê dois números inteiros e imprime uma contagem de 1 até a diferença entre eles. Se o primeiro for maior que o segundo, lança `ParametrosInvalidosException` com a mensagem "o segundo parâmetro deve ser maior que o primeiro" — que o `main` captura e mostra sem stack trace.

```java
static void contar(int parametroUm, int parametroDois) throws ParametrosInvalidosException {
    if (parametroUm > parametroDois) throw new ParametrosInvalidosException();
    for (int i = 1; i <= parametroDois - parametroUm; i++) System.out.println("Imprimindo o número " + i);
}
```

## Rodar

```bash
javac -d bin src/*.java
java -cp bin Contador
```

Exemplo: primeiro parâmetro `2`, segundo `6` → imprime 1, 2, 3, 4. Primeiro `6`, segundo `2` → "O segundo parâmetro deve ser maior que o primeiro".

> Projeto de estudo do bootcamp Java da DIO.
