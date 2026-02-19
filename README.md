# ⚙️ Batch Processing & Sorting System

## 📌 Descrição

Projeto desenvolvido em Python focado no processamento de dados em batches e na implementação de algoritmos clássicos de ordenação.

O sistema processa um ficheiro CSV contendo valores numéricos, divide-o em batches de diferentes tamanhos, ordena cada batch alternando entre ordem crescente e decrescente, e calcula os valores mínimos e máximos de cada lote.

Inclui ainda uma análise experimental de desempenho e complexidade temporal dos algoritmos utilizados.

---

## 🎯 Objetivos

- Implementar algoritmos clássicos de ordenação (Merge Sort, Selection Sort, Bubble Sort).
- Processar dados em batches de dimensão variável.
- Comparar desempenho dos algoritmos em diferentes volumes de dados.
- Implementar uma estrutura de fila baseada em NumPy.
- Validar precisão e consistência através de testes automatizados.

---

## 🧱 Arquitetura do Sistema

### 📂 source.py
- Leitura do ficheiro CSV.
- Gestão do estado da leitura.
- Geração de batches de dados.

### 🧠 main.py
- Implementação dos algoritmos de ordenação.
- Alternância entre ordenação ascendente e descendente.
- Processamento global dos batches.
- Medição do tempo de execução.
- Visualização gráfica do desempenho com Matplotlib.

### 📦 target.py
- Implementação de uma fila baseada em NumPy.
- Versão estendida com comportamento de fila circular.
- Armazenamento dos resultados (batch, mínimo, máximo).

### 🧪 testes.py
- Validação do tamanho dos batches.
- Testes de correção da ordenação.
- Teste de precisão entre métodos de ordenação.
- Teste da relação entre tamanho do batch e número total de batches.

---

## 📊 Análise de Complexidade

A análise experimental demonstra:

- Merge Sort apresenta crescimento compatível com complexidade O(n log n).
- Selection Sort apresenta crescimento aproximadamente linear e menos eficiente para grandes volumes.
- O aumento do tamanho do batch impacta diretamente o tempo de execução.
- O Merge Sort mostra maior eficiência relativa para grandes conjuntos de dados.

---

## 🛠 Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib

---

## 🧠 Competências Demonstradas

- Implementação manual de algoritmos clássicos
- Programação modular orientada a objetos
- Estruturação de processamento por batches
- Implementação de fila circular
- Análise de complexidade temporal
- Testes automatizados
- Avaliação experimental de desempenho
- Visualização de resultados
