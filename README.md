```markdown
# Otimizando a Performance do PostgreSQL no GCP: Insights, Extensões e Logs

Material de apoio da palestra apresentada no **DevFest Campinas 2026**.  
Aqui estão reunidas as consultas SQL práticas, as *flags* recomendadas para o Cloud SQL e todas as documentações oficiais do Google Cloud usadas como referência.

---

## Resumo da Abordagem em 3 Camadas

1. **Cloud SQL Query Insights + SQLcommenter:** Triagem visual rápida em tempo real (CPU, I/O Wait, Locks) e rastreamento da origem da query na aplicação/ORM.
2. **`pg_stat_statements`:** Métricas granulares acumuladas (tempo total, número de chamadas, leitura de memória vs. disco).
3. **pgBadger:** Análise estrutural e histórica via logs (checkpoints, autovacuum, picos de conexões e cadeias de locks).

---

## Flags Essenciais no Cloud SQL (PostgreSQL)

### Para `pg_stat_statements`
* `pg_stat_statements.track = all` — Captura também chamadas aninhadas (*Functions* e *Procedures*).
* `pg_stat_statements.max` — Define o limite de instruções rastreadas em memória.
* `track_io_timing = on` — Habilita a medição de tempo real de leitura e escrita em disco.

### Para `pgBadger` (Pipeline: Cloud SQL → Cloud Logging → Log Sink → Cloud Storage)
* `log_min_duration_statement = 1000` — Registra queries mais lentas que 1 segundo (ajuste conforme o ambiente).
* `log_checkpoints = on`
* `log_lock_waits = on`
* `log_connections = on`
* `log_disconnections = on`
* `log_autovacuum_min_duration = 0`

> **Atenção:** Verifique na documentação oficial quais *flags* exigem reinicialização da instância e avalie o impacto de verbosidade dos logs antes de aplicá-las em produção.

---

## Consultas SQL Práticas (`pg_stat_statements`)

### 1. Habilitar a extensão e resetar estatísticas (pós-deploy)
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Execute após deploys ou testes de carga para limpar o histórico acumulado
SELECT pg_stat_statements_reset();

```

### 2. Top 5 Vilões de Custo (Tempo Total Acumulado)

Identifica as queries que mais consomem tempo do banco cruzando frequência (`calls`) e impacto percentual.

```sql
SELECT
    substring(query, 1, 60) AS query_curta,
    calls AS chamadas,
    round(total_exec_time::numeric, 2) AS tempo_total_ms,
    round((total_exec_time / calls)::numeric, 2) AS tempo_medio_ms,
    round((100 * total_exec_time / sum(total_exec_time) OVER ())::numeric, 2) AS pct_impacto
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 5;

```

### 3. Caçador de I/O (Cache Hit Ratio)

Detecta queries que estão forçando leitura em disco (`shared_blks_read`) em vez de aproveitar a memória RAM (`shared_blks_hit`). Meta recomendada em workloads transacionais: acima de 95%.

```sql
SELECT
    substring(query, 1, 60) AS query_curta,
    calls,
    shared_blks_hit AS leituras_memoria,
    shared_blks_read AS leituras_disco,
    round(
        (shared_blks_hit::numeric / (shared_blks_hit + shared_blks_read + 0.01)) * 100, 2
    ) AS cache_hit_ratio_pct
FROM pg_stat_statements
WHERE (shared_blks_hit + shared_blks_read) > 1000
ORDER BY shared_blks_read DESC
LIMIT 5;

```

---

## Referências Oficiais do Google Cloud

### Visão Geral e Pontos Cegos

* [A definitive guide to the Database Observability with Cloud SQL](https://cloud.google.com/blog/products/databases/guide-to-the-database-observability-with-cloud-sql)
* [Database observability for developers: introducing Cloud SQL Insights](https://cloud.google.com/blog/products/databases/mysql-database-performance-monitoring)
* [Designing System insights – a simplified DB system monitoring](https://cloud.google.com/blog/products/databases/designing-system-insights-a-simplified-db-system-monitoring)
* [Use system insights to improve system performance](https://docs.cloud.google.com/sql/docs/postgres/use-system-insights)
* [New query insights capabilities for Cloud SQL Enterprise Plus](https://cloud.google.com/blog/products/databases/new-query-insights-capabilities-for-cloud-sql-enterprise-plus)

### Cloud SQL Query Insights & SQLcommenter

* [Monitor query performance with Query Insights](https://cloud.google.com/sql/docs/postgres/using-query-insights)
* [Improve database observability with SQLcommenter](https://www.google.com/search?q=https://cloud.google.com/blog/products/databases/improve-database-observability-with-sqlcommenter)

### Flags, Extensões e Exportação de Logs (pgBadger)

* [Configure database flags (Cloud SQL for PostgreSQL)](https://cloud.google.com/sql/docs/postgres/flags)
* [PostgreSQL extensions no Cloud SQL](https://cloud.google.com/sql/docs/postgres/extensions)
* [Route logs to supported destinations (Cloud Logging)](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)
* [View logs routed to Cloud Storage](https://docs.cloud.google.com/logging/docs/export/storage)

### Troubleshooting e Boas Práticas Operacionais

* [Diagnose issues (Cloud SQL for PostgreSQL)](https://cloud.google.com/sql/docs/postgres/diagnose-issues)
* [Optimize high CPU usage in instances](https://docs.cloud.google.com/sql/docs/postgres/optimize-cpu-usage)
* [Optimize high memory usage](https://www.google.com/search?q=https://cloud.google.com/sql/docs/postgres/optimize-memory-usage)
* [General best practices for Cloud SQL for PostgreSQL](https://www.google.com/search?q=https://cloud.google.com/sql/docs/postgres/best-practices/general)
* [Operational guidelines for Cloud SQL for PostgreSQL](https://www.google.com/search?q=https://cloud.google.com/sql/docs/postgres/best-practices/operational-guidelines)
* [Manage database connections](https://cloud.google.com/sql/docs/postgres/manage-connections)

---

## Contato

* **Palestrante:** Emerson dos Santos Queiroz
* **LinkedIn:** [https://www.linkedin.com/in/emerson-dos-santos-queiroz-95595761/](https://www.linkedin.com/in/emerson-dos-santos-queiroz-95595761/)
* **GitHub:** [https://github.com/isonux/](https://github.com/isonux/)

```

```
