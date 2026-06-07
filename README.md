# Xiaobei 0971 Template Preference Store Sidecar Readonly Apply Review

This review area contains the 0971A-F sidecar readonly apply artifacts.

Scope:
- Generate sidecar candidate payload and preflight evidence only.
- Target path remains a candidate: platform_core/template_preference_store_sidecar/template_preferences.v0.synthetic.json
- No sidecar directory or file is created, and no preference is written.

Local validation:

```powershell
python -m py_compile scripts/validate_template_preference_store_sidecar_readonly_apply_scope_contract_0971A.py scripts/validate_template_preference_store_sidecar_payload_schema_contract_0971B.py scripts/validate_template_preference_store_sidecar_payload_candidate_apply_0971C.py scripts/validate_template_preference_store_sidecar_preflight_readonly_apply_0971D.py scripts/validate_template_preference_store_sidecar_readonly_apply_smoke_0971E.py scripts/validate_template_preference_store_sidecar_readonly_apply_v0_seal_0971F.py
python scripts/validate_template_preference_store_sidecar_readonly_apply_v0_seal_0971F.py --root . --external-dir reports/0971F_TEMPLATE_PREFERENCE_STORE_SIDECAR_READONLY_APPLY_V0_SEAL_20260607_085828
```

Key status:
- 0971A=CONTRACT_PASS
- 0971B=CONTRACT_PASS
- 0971C=PASS
- 0971D=PASS
- 0971E=PASS
- 0971F=SEALED
- NEXT_STAGE=0972A_TEMPLATE_PREFERENCE_STORE_SIDECAR_ACTUAL_APPLY_GATE
