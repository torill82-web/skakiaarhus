# Logisk datamodel
Alle tabeller med UUID, timestamps og relevante FK/indexes. Implementer SQL-migrationer og RLS.

- sources: name, url, enabled, region_hint, adapter_key, discovery_config, last_success_at, failure_count.
- organizers: name, website, city, description.
- venues: name, address, postcode, city, optional coordinates.
- activities: organizer_id, title, type, venue_id, audience_allowed, audience_recommended, age_min/max, access_type, membership_details, level, registration_required (nullable), registration_url, price_text, description, status.
- schedules: activity_id, timezone, local_start, local_end, recurrence_rule (RFC 5545), valid_from/to, exceptions; ukendt slutdato må ikke betyde uendeligt bekræftet.
- occurrences: activity_id, schedule_id nullable, start_at, end_at nullable, local_date, date_precision, status, venue_override; unik stabil forekomstnøgle. Enkeltstående events har én forekomst. Dato uden tid må ikke vises som midnat.
- observations: source_id, external_id, canonical_url, fetched_at, content_hash, extracted_json, evidence_json; unik observation per kilde/id/hash.
- event_sources: activity_id, occurrence_id nullable, observation_id, field_provenance.
- editorial_notes: scope_type, scope_id, public_text, private_text, links, visibility, applicability, author_id, updated_at.
- overrides: scope_type/id, field, value_json, reason, author_id, active; eksplicit prioritet forekomst > aktivitet > arrangørregel > kilderegel > observation.
- review_items: target, field, reason, evidence, proposed_values, fingerprint, status, resolution, resolved_by/at; dedup åbne spørgsmål.
- rules: scope, condition_json, result_json, evidence, active, review_on_conflict.
- ingestion_runs: source_id, started_at, ended_at, status, counts, error_summary.
- audit_log: actor, action, entity, before/after, timestamp.
- notification_log: review fingerprint, delivery status, sent_at; undgå dubletmails.

Offentlig read model samler kun godkendte data og offentlige noter. Bevar forskellen mellem ukendt, nej og ikke relevant. Aflysning er status, ikke sletning. Brug DB constraints til scope-integritet og enum-værdier. Redaktionel tekst må ikke indgå i automatisk overskrivning.
