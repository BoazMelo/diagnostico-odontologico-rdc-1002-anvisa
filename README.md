# Diagnóstico Situacional Odontológico — RDC ANVISA nº 1.002/2025 (AI Skill)

Skill de Inteligência Artificial para conduzir **diagnóstico situacional**, **auditoria sanitária**, **análise de biossegurança** e **plano de ação 5W3H** em serviços de assistência odontológica no Brasil.

A ferramenta atende **consultórios individuais**, **clínicas odontológicas privadas**, **unidades do SUS (UBS, USF, CEO)** e **clínicas-escola**, tratando o consultório como uma minicentral de processamento de materiais conforme a legislação vigente.

## Autor e contato

**Boaz Melo** — enfermeiro, Responsável Técnico da UCEM (Unidade Central de Esterilização de Materiais) de Marília/SP e consultor em CME e biossegurança para consultórios.

Instagram (contato preferencial): [@enf.boazmelo](https://www.instagram.com/enf.boazmelo/)

Se esta ferramenta ajudar no seu serviço, deixe uma estrela ⭐ no repositório — isso ajuda outros profissionais a encontrá-la.

---

## Base Legal Integrada

A skill audita o serviço odontológico cruzando as exigências das seguintes normas brasileiras:

- **RDC ANVISA nº 1.002/2025:** Boas Práticas de Funcionamento para Serviços de Assistência Odontológica.
- **RDC ANVISA nº 15/2012:** Requisitos de boas práticas para o processamento de produtos para saúde (CME) — usada aqui apenas como **referência técnica complementar**, pois quem regula o consultório odontológico é a RDC nº 1.002/2025.
- **RDC ANVISA nº 222/2018:** Gerenciamento de Resíduos de Serviços de Saúde (PGRSS).
- **RDC ANVISA nº 36/2013:** Ações para a Segurança do Paciente (Núcleo de Segurança do Paciente - NSP).
- **RDC ANVISA nº 611/2022:** Requisitos sanitários para serviços de radiologia diagnóstica.
- **NR-32 (MTE):** Segurança e Saúde no Trabalho em Serviços de Saúde.
- **ABNT NBR 9050:** Acessibilidade a edificações, mobiliário, espaços e equipamentos urbanos.
- **Portaria GM/MS nº 12.503/2026** (DOU de 17/11/2026): Rede de Atenção à Saúde Bucal (RASB) no SUS.

---

## O que esta Skill entrega

Ao receber anotações de visita técnica ou conduzir uma coleta guiada, a skill gera três documentos estruturados para revisão e assinatura do Responsável Técnico, antes de qualquer protocolo junto à Vigilância Sanitária, CRO ou Secretaria de Saúde:

1. **Relatório de Diagnóstico Situacional:** Tabela estruturada em 6 blocos (Fato observado, Norma aplicável, Status de conformidade e Classificação de risco) com termo formal de **Ciência do Responsável Técnico e Representante Legal**.
2. **Matriz SWOT (FOFA) Sanitária:** Síntese de forças, fraquezas críticas, oportunidades operacionais e ameaças regulatórias.
3. **Plano de Ação 5W3H:** Cronograma dividido em três horizontes (Imediato 0–30 dias, Curto/Médio Prazo 31–90 dias e Longo Prazo +90 dias).

---

## Os 6 Blocos Auditados

1. **Estrutura Física, Acessibilidade e Equipamentos:** Revestimentos, lavatório exclusivo, sanitários (NBR 9050), DML, radiologia e sedação (Classe I e Classe II).
2. **Gestão de Água, Equipos e Superfícies:** Integridade de mangueiras, drenagem obrigatória ao final do expediente (Art. 42) e desinfecção de superfícies.
3. **Processamento de Dispositivos Médicos (CME Odontológica):** Fluxo unidirecional, bancada de pré-limpeza (cuba com afastamento mínimo de 30 cm em modelos centralizados/terceirizados), embalagens ANVISA e bloqueio de práticas proibidas (aldeídos e imersão de tubetes anestésicos).
4. **Monitoramento da Esterilização e Rastreabilidade:** Qualificação de autoclaves, indicadores químicos (Classes 1, 5 e 6), indicador biológico (IB) e armazenamento PEPS/FIFO.
5. **Governança, Segurança do Paciente e NR-32:** Licença Sanitária, RT (CRO), POPs, NSP, vacinação, EPIs e educação permanente.
6. **Resíduos (PGRSS) e Interfaces (SUS / Terceiros):** Segregação (Grupos A, B, D e E), manifesto de coleta e logística com CME centralizada (UCEM/SUS).

---

## Como Usar

1. Copie o arquivo `SKILL.md` deste repositório.
2. Importe a skill no seu ambiente de IA compatível (Gemini, Claude, ChatGPT ou agentes locais).
3. Inicie a auditoria com um comando direto:

```text
Faça o diagnóstico situacional pela RDC 1002/2025 para uma clínica privada com 2 consultórios Classe I e esterilização própria.
```

Consulte um modelo de saída completa em [`examples/exemplo-diagnostico-clinica-privada.md`](examples/exemplo-diagnostico-clinica-privada.md).

---

## Estrutura do Repositório

```text
.
├── SKILL.md                                        # Instruções completas da skill
├── README.md                                       # Documentação e guia de uso
├── LICENSE                                         # Licença MIT
└── examples/
    └── exemplo-diagnostico-clinica-privada.md      # Exemplo prático de relatório gerado
```

---

## Licença

Distribuído sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.

---

## Aviso de responsabilidade técnica

Esta ferramenta tem caráter **auxiliar e estruturador**. O diagnóstico gerado por inteligência artificial **não substitui** a inspeção técnica *in loco*, o julgamento do cirurgião-dentista Responsável Técnico nem a responsabilidade ética e legal dos profissionais e do serviço perante o CRO e a Vigilância Sanitária. Revise sempre as referências normativas vigentes antes de protocolar documentos oficiais.

## English summary

Open AI skill (in Brazilian Portuguese) for situational diagnosis, sanitary audit, SWOT analysis and a 5W3H action plan for dental services in Brazil, based on ANVISA RDC 1.002/2025. It turns technical-visit notes into structured, reviewable documents and flags anything not reported as "pending on-site verification" instead of assuming compliance. A full English version is planned. If it helps you, please star ⭐ this repository.

## Ferramenta online gratuita

Use direto no celular, sem instalar nada: https://boazmelo.github.io/diagnostico-odontologico-rdc-1002-anvisa/
