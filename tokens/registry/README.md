# tokens/registry

Holds: REGISTRY tokens, the governed vocabularies and registers that documents refer to (for example the change-tag list), one CSV per vocabulary, plus the crosswalk from the old family names to the current token paths.
Does not hold: DESIGN tokens (see `dtcg-vault/`), SCHEMA entries (document structure), tenant values (a tenant's own media-assets repo), or anything copied from a client document.
Added by: a REGISTRY-TOKEN-CHANGE draft that names its owning archive's approval and carries `touches_published_record: true | false`; project-design commits it.
