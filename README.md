# ⛽ FuelCalc: Calculadora de Combustível

FuelCalc é um aplicativo Android simples e intuitivo desenvolvido para ajudar motoristas a estimar o custo total de combustível para uma viagem. Ao inserir o preço do combustível por litro, o consumo médio do veículo e a distância total da viagem, o aplicativo calcula o gasto final com precisão.

Este projeto foi criado como parte do **Desafio 10D Challenge** da Escola **NovaEra Tech**.

## ✨ Funcionalidades

* **Cálculo Rápido:** Estime o custo total de combustível para qualquer viagem.
* **Revisão de Dados:** Tela de resumo para revisar os valores inseridos (Preço/Litro, Consumo e Distância) antes de ver o resultado.
* **Interface Intuitiva:** Design limpo e fluxo de navegação guiado passo a passo.

## 📐 Fórmula de Cálculo

O cálculo realizado pelo aplicativo é baseado na seguinte fórmula:

$$\text{Custo Total} = (\frac{\text{Distância}}{\text{Consumo por Litro}}) \times \text{Preço do Combustível}$$

**Exemplo de uso (com os dados da demonstração):**

* **Preço do Combustível:** 5.0
* **Consumo por Litro:** 12 km/l
* **Distância da Viagem:** 490 km

O resultado final exibido é **200.0**.

## 📸 Screenshots e Demonstração

| Introdução | Preço do Combustível | Consumo por Litro | Distância da Viagem | Resultado |
| :---: | :---: | :---: | :---: | :---: |
| <img width="180" alt="Screenshot_20251214_145809" src="https://github.com/user-attachments/assets/cf95addb-4c03-4faf-9604-951437af4f65" /> | <img width="180" alt="Screenshot_20251214_145758" src="https://github.com/user-attachments/assets/a40ecfce-1180-44c0-ba2f-1c0389eed1dc" /> | <img width="180" alt="Screenshot_20251214_145748" src="https://github.com/user-attachments/assets/9f30f602-1b91-468e-bca5-44ae634d14c8" /> | <img width="180" alt="Screenshot_20251214_145738" src="https://github.com/user-attachments/assets/5056fbf5-44f1-4046-8057-f9cd1b0ea82e" /> | <img width="180" alt="Screenshot_20251214_145622" src="https://github.com/user-attachments/assets/ee2806b3-a4f0-4a1b-88dc-56edc359fd52" /> |


### Vídeo de Demonstração

| <video src="https://private-user-images.githubusercontent.com/115055487/526320447-d6d003e0-919f-4cc6-855c-50d9db39dbb4.mp4" width=400 /> |

## 🛠️ Tecnologias

* 100% Kotlin
* Android SDK (Native)
* **Interface:** XML/Views
* **Navegação:** Navigation Component
* Outras bibliotecas relevantes.

## 🙏 Agradecimentos

Gostaria de expressar minha gratidão à **Escola NovaEra Tech** pelo Desafio 10D Challenge, que proporcionou a estrutura e o incentivo para o desenvolvimento deste projeto.

Um agradecimento especial ao **Roque Buarque Junior** por compartilhar seu conhecimento e por todo o aprendizado valioso transmitido durante o curso, que foi fundamental para a construção desta aplicação.

## 📄 Licença
```
The MIT License (MIT)

Copyright (c) 2024 Roque Buarque Junior

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
