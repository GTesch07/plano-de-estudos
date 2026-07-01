# 📚 Plano de Estudos — Cloud | Redes | Dev | Banco de Dados

## 🎯 Prioridades
1. **Cloud (AWS)** — aprofundamento + prática (já tem Cloud Practitioner)
2. **Redes (CCNA/MTCNA)**
3. **Desenvolvimento (Java/DevOps)**
4. **Banco de Dados (SQL)**

---

## 🗓️ Cronograma Semanal

| Dia | 19h–21h | 21h–23h |
|---|---|---|
| **Segunda** | ☁️ Cloud — Teoria | 🌐 Redes — Teoria |
| **Terça** | ☁️ Cloud — Labs práticos | 💻 Dev (Java) |
| **Quarta** | 🌐 Redes — Teoria/Packet Tracer | 🗄️ SQL — Exercícios |
| **Quinta** | ☁️ Cloud — Labs práticos | 💻 Dev (DevOps) |
| **Sexta** | 🌐 Redes — Revisão/Simulado | Livre / Revisão leve |
| **Sábado** | Bloco 1 (manhã/tarde): ☁️ Cloud — projeto prático (2-3h) | Bloco 2: 🌐 Redes — Lab GNS3/Packet Tracer (2h) |
| **Domingo** | 💻 Dev + 🗄️ SQL (2h) | Revisão geral da semana + planejamento da próxima (1h) |

**Distribuição semanal aproximada:** Cloud ~8h | Redes ~6h | Dev ~4h | SQL ~3h
> Ajuste os blocos conforme a proximidade das provas (ex: nas 2 semanas antes do exame AWS, dobre o tempo de Cloud temporariamente).

### Tempo livre durante o dia (uso opcional)
- Podcasts/vídeos leves sobre o tema do dia (ex: canal Jeremy's IT Lab para redes, AWS re:Post)
- Flashcards (Anki) — termos AWS, portas/protocolos de redes, comandos SQL
- Leitura de documentação oficial em pequenos trechos

---

## ☁️ 1. Cloud (AWS) — Aprofundamento

**Objetivo sugerido:** AWS Solutions Architect – Associate (ou Developer Associate, já que você mexe com Java/DevOps)

- [ ] Revisão geral pós-Cloud Practitioner (gaps de conhecimento)
- [ ] EC2, VPC, S3, IAM (fundamentos avançados)
- [ ] RDS, Load Balancer, Auto Scaling
- [ ] Lambda, API Gateway, ECS/EKS (se for trilha Developer)
- [ ] Well-Architected Framework
- [ ] Labs práticos no Free Tier (criar VPC, subnets, EC2, S3 bucket policy)
- [ ] Simulados (Tutorials Dojo, Stephane Maarek no Udemy)

**Recursos:** AWS Skill Builder (gratuito), Stephane Maarek (Udemy), Adrian Cantrill, Tutorials Dojo (simulados)

---

## 🌐 2. Redes (CCNA / MTCNA)

- [ ] Modelo OSI/TCP-IP na prática
- [ ] Subnetting (treino diário até ficar automático)
- [ ] VLANs, Trunking, STP
- [ ] Roteamento estático e dinâmico (OSPF)
- [ ] ACLs, NAT
- [ ] Packet Tracer / GNS3 — laboratórios práticos
- [ ] MTCNA: RouterOS básico, firewall, wireless Mikrotik

**Recursos:** Jeremy's IT Lab (YouTube, gratuito, trilha CCNA completa), Cisco NetAcad, MikroTik Training oficial (MTCNA)

---

## 💻 3. Desenvolvimento (Java/DevOps)

- [ ] Java core (revisão de OOP, coleções, streams)
- [ ] Spring Boot (API REST)
- [ ] Git/GitHub — fluxo completo (branches, PR, merge)
- [ ] Docker — containers, Dockerfile, docker-compose
- [ ] CI/CD básico (GitHub Actions)
- [ ] Projeto prático: API Java + Docker + deploy na AWS (integra com o estudo de Cloud!)

---

## 🗄️ 4. Banco de Dados (SQL)

- [ ] SQL básico (SELECT, JOIN, GROUP BY, subqueries)
- [ ] Modelagem de dados (normalização)
- [ ] Índices e performance
- [ ] Prática diária em SQLZoo / LeetCode SQL / HackerRank
- [ ] Integração com projeto Java (JDBC/JPA)

---

## 🧩 Estrutura sugerida no Trello

**Board: "Plano de Estudos 2026"**

### Listas:
1. **📥 Backlog** — todos os tópicos de todas as áreas
2. **📅 Esta Semana** — o que foi puxado do backlog pro cronograma atual
3. **🔄 Em Andamento**
4. **✅ Concluído**
5. **🔁 Revisão** — tópicos pra revisar depois de um tempo (repetição espaçada)

### Labels (cores por área):
- 🔵 Azul = Cloud
- 🟢 Verde = Redes
- 🟠 Laranja = Dev
- 🟣 Roxo = Banco de Dados

### Cada card deve ter:
- Checklist de subtópicos
- Data de vencimento (alinhada ao cronograma semanal)
- Link de recurso (curso, doc, vídeo)
- Comentário final: "o que aprendi / dúvidas"

### Card fixo "🎯 Metas do mês"
- Meta de certificação alvo (ex: AWS SAA até [data])
- Progresso em % por área

---

## ✅ Dicas de execução
- Revise sempre o card do dia anterior por 10 min antes de começar um novo tópico (retenção)
- Domingo à noite: mova os cards da próxima semana pra lista "Esta Semana" — isso evita se perder
- A cada 15 dias, faça uma sessão só de revisão geral (spaced repetition) das 4 áreas
- Priorize projetos práticos que cruzam áreas (ex: app Java rodando em container na AWS, consultando banco SQL) — isso reforça tudo ao mesmo tempo
