# Análise do Código e Documentação

## Breve relatório das observações encontradas

Este projeto apresenta a implementação de um modelo simples de Machine Learning voltado para execução em sistemas embarcados, com foco no uso do **ESP32**. A proposta principal do código é demonstrar o fluxo completo de treinamento, conversão, otimização e execução de um modelo em um dispositivo com recursos limitados.

---

## Objetivo do código

O código tem como objetivo treinar um modelo capaz de aproximar o comportamento de uma função matemática, neste caso uma curva semelhante à função seno.

Após o treinamento, o modelo é convertido para o formato **TensorFlow Lite**, possibilitando sua utilização em ambientes embarcados.

O fluxo geral observado é:

```text
Treinamento do modelo
↓
Conversão para TensorFlow Lite
↓
Quantização do modelo
↓
Execução no ESP32
↓
Análise da saída gerada
```

---

## Técnica de compressão identificada

A principal técnica de compressão observada no código é a **quantização pós-treinamento para INT8**.

Essa técnica converte valores originalmente representados em ponto flutuante, como `float32`, para valores inteiros de 8 bits, isto é, `int8`.

```text
float32 → int8
```

Essa conversão é importante para sistemas embarcados, pois reduz o tamanho do modelo, diminui o uso de memória e melhora a eficiência da execução em dispositivos com menor capacidade de processamento.

---

## Evidências encontradas no código

A quantização pode ser identificada na configuração do conversor do TensorFlow Lite.

O código utiliza otimização automática por meio da seguinte instrução:

```python
converter.optimizations = [tf.lite.Optimize.DEFAULT]
```

Também é definido que o modelo deve utilizar operações inteiras de 8 bits:

```python
converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS_INT8]
```

Além disso, as entradas e saídas do modelo são configuradas como `int8`:

```python
converter.inference_input_type = tf.int8
converter.inference_output_type = tf.int8
```

Outro ponto relevante é o uso de um conjunto de dados representativo, utilizado durante o processo de quantização.

Esse conjunto auxilia na calibração dos valores, permitindo que o TensorFlow Lite estime as faixas numéricas adequadas para a conversão do modelo.

---

## Análise da saída obtida

<img width="915" height="458" alt="projeto2_denise" src="https://github.com/user-attachments/assets/1648d588-5da8-4d7d-ac3d-65ae522b44a8" />
A saída gerada pelo ESP32 foi analisada a partir dos valores `x_value` e `y_value` impressos pelo dispositivo.

O comportamento observado no gráfico indica que o modelo conseguiu reproduzir aproximadamente o padrão esperado da função seno.

A curva inicia próxima de zero, cresce até valores próximos de `1`, reduz novamente, cruza a região próxima de zero e atinge valores negativos próximos de `-1`.

| Observação encontrada | Interpretação |
|---|---|
| A saída inicia próxima de `0` | Comportamento esperado no início da função seno |
| A curva atinge valores próximos de `1` | O modelo identifica o pico positivo da função |
| A saída retorna para valores próximos de `0` | Indica a transição esperada no ciclo da função |
| A curva atinge valores próximos de `-1` | O modelo identifica o pico negativo da função |
| A curva apresenta comportamento suave | O modelo aprendeu o padrão geral da função |

Com isso, observa-se que o modelo embarcado apresentou uma saída coerente com o comportamento esperado, mesmo após a conversão e quantização.

---

## Observações 

Durante a análise do código, foram identificados os seguintes pontos positivos:

- o código apresenta um fluxo completo de criação de um modelo para sistemas embarcados;
- utiliza TensorFlow Lite, formato adequado para dispositivos com recursos limitados;
- aplica quantização INT8, reduzindo o custo computacional do modelo;
- utiliza conjunto de dados representativo para apoiar a quantização;
- permite validar o funcionamento do modelo diretamente no ESP32;
- a saída obtida apresenta comportamento compatível com a função esperada.


---

## Conclusão

Conclui-se que o código utiliza **quantização pós-treinamento INT8** como técnica de compressão e otimização para execução em sistemas embarcados.

A análise da saída indica que o modelo conseguiu representar aproximadamente o comportamento esperado da função seno no ESP32.

Dessa forma, o projeto demonstra de maneira adequada como um modelo de Machine Learning pode ser treinado, convertido, comprimido e executado em um dispositivo com recursos limitados.

