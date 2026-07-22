# 📊 Análise da Saúde Escolar no Nordeste: Exposição a Ambulantes & Foco em Pernambuco

> **Projeto de Portfólio de Análise de Dados**  
> **Ferramenta:** Microsoft Excel  
> **Fonte dos Dados:** Microdados da PeNSE (Pesquisa Nacional de Saúde do Escolar) - IBGE 2024  
> **Autor:** Douglas Galdino  

---

## 🎯 Análise de Dados Pública aplicada à Saúde Escolar: O cenário de Pernambuco

Como estudante de Análise de Dados, decidi iniciar meus projetos de portfólio unindo áreas do meu interesse. Para este primeiro estudo, utilizei o Excel para extrair e tratar os microdados da **PeNSE (Pesquisa Nacional de Saúde do Escolar - IBGE)**.

O objetivo foi entender a frequência com que os estudantes de 13 a 17 anos das capitais do Nordeste (escolas públicas e privadas) consomem alimentos em **"pontos alternativos de venda"** (como ambulantes e camelôs em volta das escolas) locais associados à alta oferta de ultraprocessados e bebidas açucaradas (excluindo água).

Optei por focar a análise nos dois extremos: **"Sem consumo" vs "3 dias ou mais"**, não aplicando para a análise os alunos que consomem raramente ou de 1 a 2 dias na semana. Focar nos extremos ajuda a enxergar melhor os hábitos de consumo de cada região, deixando o gráfico mais limpo e fácil de entender.

![Visualização Final](grafico-principal.png)
Figura 1: Gráfico final destacando Pernambuco e os extremos comportamentais em relação aos estados vizinhos.

---

## 💡 Insights Identificados

Ao isolar os dados e olhar de perto para Pernambuco, encontrei 3 insights principais:

1. **Exposição acima da média regional:** Enquanto na média do Nordeste **28,3%** dos alunos passam a semana sem comprar de ambulantes, em Pernambuco esse número cai para **24,0%** (o menor índice da região). Isso significa que os estudantes pernambucanos estão mais expostos a esse mercado do que a média dos estados vizinhos.
   
2. **Consumo frequente (alerta):** Quase 1 em cada 5 estudantes pernambucanos (**19,6%**) declararam consumir nesses locais **3 dias ou mais por semana**, colocando o estado no segundo maior consumo recorrente no Nordeste.
   
3. **O Efeito Balança:** O baixo índice de estudantes no *"Sem consumo"* em Pernambuco está diretamente ligado ao alto índice no consumo frequente. Isso indica que o jovem pernambucano, além de consumir mais de ambulantes, tende a adotar um hábito fixo e recorrente na semana.

> **📌 Conclusão:** Esses números acendem um alerta importante para a necessidade de ações de educação alimentar e intervenções de saúde pública diretamente nas escolas do estado, mapeando o entorno escolar para entender esse comportamento.  
>  
> *O tratamento de dados (usando filtros estratégicos e design focado na clareza) é capaz de transformar planilhas complexas em respostas exatas para a sociedade.*

---

## 🛠️ 1. Pipeline de Tratamento de Dados (Data Cleaning)

Para transformar a base bruta do IBGE em uma visualização focada no negócio, o projeto seguiu as etapas abaixo:

### 1.1 Coleta e Estado Inicial dos Dados
A base bruta continha múltiplas variáveis estatísticas (como intervalos de confiança de 95% e segmentação por dependência administrativa pública/privada), gerando poluição visual.

![Planilha Bruta do IBGE](tabela-original.png)
Figura 2: Estrutura inicial dos dados brutos baixados do site do IBGE.

---

## 📐 2. Filtragem e Decisão de DataViz (Redução de Ruído) / Validação Estatística

* **2.1 Isolamento exclusivo:** Filtragem aplicada exclusivamente para as capitais do Nordeste.

![Tabela Inicial](limpeza-grafico.png)
Figura 3: Processo de Limpeza e Tratamento (Data Cleaning) Capitais do Nordeste com todas as colunas de frequência no percentual.
   
* **2.2 Base final estruturada para o gráfico e Validação Estatística:**

  * **Seleção focada nos dois extremos de consumo:** (*"Sem consumo"* vs. *"3 dias ou mais"*), omitindo categorias intermediárias (*raramente* e *1 ou 2 dias*) para evidenciar padrões de comportamento de forma clara.
  * **Média Regional:** Para embasar a análise comparativa de Pernambuco com o cenário regional, foi utilizada a função `=MÉDIA()` sobre os dados das capitais nordestinas.
 
    ![Limpeza Final e Formula](formula-media.png)   
Figura 4: Tabela Final (Extremos Selecionados) e estruturada para o gráfico / Cálculo da média regional utilizado como linha de referência no estudo.

Como Replicar este Projeto

1-	Baixe o arquivo pense_2024_analise_pernambuco_tratada.xlsx disponível neste repositório.
2-	Abra a aba Dados_Tratados.
3-	Selecione as colunas de estados e os dois extremos usando Ctrl + Clique.
4-	Insira um Gráfico de Colunas Agrupadas no Excel e aplique o tema escuro.
5-  Documento disponivel em Word Documentacao_Projeto_PeNSE.docx
