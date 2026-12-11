# Arkitektur (foreslået)
Next.js + TypeScript + Tailwind på Netlify; Supabase PostgreSQL og Auth; Python scraper (BeautifulSoup, Playwright kun ved behov); OpenAI API med struktureret output; GitHub Actions dagligt; Resend til mail.

Pipeline: source adapter -> rå observation -> normalisering -> schema-validering -> match/dedup -> regler og redaktionelle overrides -> review eller publicering -> offentlig read model.

Brug transaktioner og idempotente upserts. Lås samtidige runs; retry med backoff og timeout. Log per kilde, antal observationer, fejl og seneste succes. Alert efter fx tre fejlede kørsler (konfigurerbart). Bevar sidste valide data. Gem korte nødvendige kildeuddrag, ikke hele sider permanent. Vis kildelinks og egne korte beskrivelser frem for at kopiere lange tekster.

RLS: offentlig læsning kun publicerede visninger; admin adgang via servervalideret rolle; service role kun server/CI. Private noter, rådata og review aldrig offentlige. Secrets i miljøvariabler, aldrig git. Beskyt admin mod uautoriserede writes og XSS; sanitér tekst og links. Ingen LLM-værktøjsadgang fra kildetekst.

Miljøvariabler: SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, OPENAI_API_KEY, RESEND_API_KEY, ADMIN_EMAIL, APP_URL. Dokumenter lokal opsætning og migrationer. Brug Europe/Copenhagen ved visning og gentagelser; UTC til instants. Daglig kørsel foreslået morgen dansk tid; GitHub cron er UTC og kan forsinkes. Priser og hostingkvoter verificeres før deployment.
