**# 🖥️ Aula do dia 09/09/2025  

## 📌 Componentes da Placa-Mãe  

<img width="606" height="607" alt="Placa-Mãe" src="https://github.com/user-attachments/assets/57741aaf-4f58-4b34-8123-a4afadfd23e9" />

<img width="2400" height="2400" alt="b650m-aula-desenhado-do-LELE" src="https://github.com/user-attachments/assets/a755edaa-49d4-404f-bd6e-2e1dfb700ce4" />  

> 📝 **Observação:** a imagem acima corresponde à aula do dia **11/09/2025**.

---

## ⚡ VRM (Voltage Regulator Module)  

<img width="1200" height="1200" alt="VRM" src="https://github.com/user-attachments/assets/8f17ff1b-e9aa-4b8e-ae66-868b84a3f523" />

- Quando o **VRM não consegue alimentar o processador**, ele esquenta e o sistema desliga.  
  → Esse fenômeno é chamado de **throttling**.  
- Se o VRM atingir **120 °C a 140 °C**, ativa-se uma **trava de segurança**.  
- **DrMOS** é mais eficiente e esquenta menos.  
- **MOSFETs** são os componentes usados no VRM para regular a energia.  

📌 **Resumo:**  
O VRM é responsável por fornecer a energia correta para o processador e memória.  
Se ele não for eficiente ou estiver sobrecarregado, pode superaquecer e comprometer a estabilidade do sistema.

---

# 🖥️ Aula do dia 11/09/2025  

## 🔧 Conectores e Componentes  

- **PWM** → conectores da FAN para controle de rotação.  
- **RGB 12V (4 pinos)** → iluminação simples.  
- **ARGB 5V (3 pinos)** → iluminação endereçável (mais efeitos).  

---

## 🔊 Speaker e Beeps  

- Quando existe um **speaker** na placa-mãe, ele emite sons de diagnóstico (**beeps**):  
  - **Bipes longos e espaçados** → problema na **memória RAM**.  
  - **Bipes rápidos sem espaços** → problema na **placa de vídeo**.  

---

## 🖥️ POST (Power-On Self Test)  

- É o **auto-teste de inicialização** realizado pela placa-mãe.  
- Identifica se os principais componentes estão funcionando corretamente.  

---

## 🔌 Conectores Importantes  

- **USB**:  
  - Portas **azuis (3.0)** → mais rápidas.  
  - Portas **pretas (2.0)** → mais lentas.  
- **SATA** → usadas para conectar SSDs e HDDs.  
- **PCIe 1x** → usado para placas adicionais como **Wi-Fi**, capturas de vídeo, etc.  

---

✨ Material produzido durante as aulas práticas de **Hardware e Arquitetura de Computadores**.  


<img width="396" height="398" alt="Capturar" src="https://github.com/user-attachments/assets/d21b04ed-74c0-4c44-b8aa-46e2b78c352a" />

1- CPU 4+4
2-VRM
3- Socket do processador 
4- PWM FAN
5- ARGB
6- Debug
7- ATX
8- USB 3.0
9- USB C
10- CHA FAN
11- SATA
12- Painel frontal
13- USB 2.0
14- Audio
15- NVME SSD
16- Placa de video 
17- Pci Express 1x
18- Pci Express 4x
19- Bateria
20- Memoria RAM
21- 


1- Socket do processador 
2- VRM
3-PWM FAN
4- Memoria
5- CPU 4+4 
6- Debug
7-ATX
8- SATA
9- 
 

# 📚 Resumo de Aulas – Hardware e Tecnologias (Setembro/2025)

Este repositório contém minhas anotações das aulas sobre **hardware de computadores**, focando em **placas-mãe, placas de vídeo e tecnologias gráficas**.  

---

## 🖥️ Aula do dia 16/09/2025 – Placas-mãe

### 🔹 AMD
- **A** → Linha de entrada (modelos básicos, custo mais acessível)  
- **B** → Linha intermediária (bom custo-benefício, mais recursos)  
- **X** → Topo de linha (alto desempenho, recursos avançados)  

### 🔹 Intel
- **H** → Linha de entrada (voltada para uso básico)  
- **B** → Linha intermediária (equilíbrio entre preço e desempenho)  
- **Z** → Topo de linha (suporte a overclock e maiores recursos)  

---

## 🎮 Aula do dia 19/09/2025 – Placas de Vídeo (Séries 30, 40 e 50)

As placas de vídeo da **NVIDIA GeForce** seguem um padrão de numeração que indica sua categoria:

- Modelos terminados em **50** → Básicas (entrada)  
- Modelos terminados em **60** → Intermediárias  
- Modelos terminados em **70** → Intermediária para topo (quase high-end)  

---

## 🚀 Aula do dia 25/09/2025 – Tecnologias Gráficas e Termos

### 🔹 Tecnologias de Renderização
- **NVIDIA → DLSS (Deep Learning Super Sampling)**  
- **AMD → FSR (FidelityFX Super Resolution)**  
- **Intel → Upscan**  

### 🔹 Sufixos das Placas AMD
- **XT** → *Extreme*  
- **XTX** → *Extreme Max*  

### 🔹 Outros Termos Importantes
- **FE (Founders Edition)** → Edição oficial do fabricante (modelo referência da NVIDIA).  
- **VRAM (Video RAM)** → Memória usada principalmente por:  
  - Jogos  
  - Inteligência Artificial  

---

## ✅ Conclusão
Essas anotações ajudam a entender como identificar **categorias de placas-mãe e de vídeo**, além de conhecer as principais **tecnologias gráficas** utilizadas pelas grandes fabricantes (**AMD, Intel e NVIDIA**).  


# 📚 Resumo das Aulas

## 🖥️ Placas-mãe

| Fabricante | Entrada | Intermediária | Topo de linha |
|------------|---------|---------------|---------------|
| **AMD**    | A       | B             | X             |
| **Intel**  | H       | B             | Z             |

---

## 🖥️ Séries de Placas de Vídeo (GeForce 30, 40 e 50)

| Final do modelo | Categoria                |
|------------------|--------------------------|
| **50**           | Básica                  |
| **60**           | Intermediária           |
| **70**           | Intermediária / Topo    |

---

## 🖥️ Tecnologias e Termos

| Fabricante | Tecnologia |
|------------|------------|
| **NVIDIA** | DLSS       |
| **AMD**    | FSR        |
| **Intel**  | Upscan     |

---

## 🔹 Sufixos AMD

| Sufixo | Significado    |
|--------|----------------|
| **XT** | Extreme        |
| **XTX**| Extreme Max    |

---

## 🔹 Outros Termos

| Termo | Significado                              |
|-------|------------------------------------------|
| **FE / Founders Edition** | Edição oficial do fabricante |
| **VRAM (uso principal)** | Jogos e Inteligência Artificial |

1080p usa mto o processador, já 4k não usa tanto o processador, usa mais a placa de video
Link para identificar gargalo
https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbEs0WGNMNlVwR2phajNRT2JzeEdZa0N1MWFKQXxBQ3Jtc0tuWF84RU5Yb3lodE04bVY2WTZyaWw1ZXc4azdNV3BhZkNFaWdwWTlZa2ZQQlRURlhzdWt3RTltQi14VW5FRlAzQ1haZWVRakVZWVFRWGNiUm52dl9Kd3R0UlNvdzFNUGFfZmhsNTZaTDdmYVBfLURSdw&q=https%3A%2F%2Fpc-builds.com%2Fpt%2Fgames%2Fbottleneck-calculator%2F&v=VpJE4KD7CFs

