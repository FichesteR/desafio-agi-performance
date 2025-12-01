# 🚀 Desafio Técnico de Performance – BlazeDemo (QA Sênior)

Este projeto contém a automação completa dos testes de **Performance** solicitados no desafio técnico, utilizando **Apache JMeter 5.6.3** e executáveis localmente ou via **GitHub Actions**.

## 🎯 Objetivo do Desafio

Avaliar a aplicação BlazeDemo no cenário:

**Compra de passagem aérea — fluxo completo até a confirmação.**

### ✔ Critério de Aceitação

- **250 requisições por segundo**
- **90th percentile < 2 segundos**

Foram criados dois testes:

1. **Teste de Carga (Load Test)** — simula comportamento sustentado por 15 minutos
2. **Teste de Pico (Spike Test)** — aumento explosivo para 250 rps em 1 segundo

---

# 🖥 Executando os Testes Localmente

## 1️⃣ Instale o JMeter (caso ainda não tenha)

Baixe e extraia:
https://jmeter.apache.org/download_jmeter.cgi

Confirme a instalação:

```
jmeter -v
```

---

# ▶ 2️⃣ Executar Teste de Carga

Dentro da pasta do projeto:

```
jmeter -n -t load-test.jmx -l results/load-test.jtl -e -o results/load-html
```

Relatório gerado em:

```
results/load-html/index.html
```

---

# ⚡ 3️⃣ Executar Teste de Pico (Spike)

```
jmeter -n -t spike-test.jmx -l results/spike-test.jtl -e -o results/spike-html
```

---

# 📊 Resultado Real Obtido

### 🔥 Teste de Carga

- Média ≈ **180–200 rps**
- Pico ≈ **~220 rps**
- **90th percentile: acima de 2s**
- Pequena taxa de erro (**0.4%**)

### ⚠ Conclusão:

O critério de aceitação **NÃO FOI ATINGIDO**, pois a aplicação não suportou 250 rps sustentados mantendo o percentil abaixo de 2s.

---

### ⚡ Teste de Pico

- O sistema aceita o pico inicial
- **Tempo explode acima de 5–10s**
- Número crescente de erros HTTP

### ⚠ Conclusão:

A aplicação **não suporta aumento instantâneo para 250 rps** sem degradação.

---

# 🏗 Pipeline – GitHub Actions

Arquivo: `.github/workflows/jmeter-performance.yml`

Funções da pipeline:

- Instala Java + JMeter
- Executa Load Test
- Executa Spike Test
- Gera relatórios HTML
- Faz upload como artifact no GitHub

---

# 🔧 Como Rodar a Pipeline

Basta fazer **push no branch `main`** ou acionar manualmente:

GitHub → Actions → **JMeter Performance Tests** → Run Workflow

---

# 🏁 Conclusão Geral

Este projeto entrega:

✔ Teste de carga  
✔ Teste de pico
✔ Relatórios HTML claros
✔ Execução local e por pipeline
