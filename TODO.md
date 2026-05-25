# PKI + TSA UPGRADE COMPLETE!

## Backend:
- PKI certs generated on register (self-CA)
- Sign returns certificate_pem + pubkey + timestamp_token
- Verify supports cert PEM or raw pubkey
- /api/timestamp GET mock TSA token

## Files Updated:
- crypto_utils.py (PKI funcs)
- key_utils.py (cert gen)
- models.py (certificate_pem)
- views.py (PKI flows + TSA)
- urls.py (timestamp)

## Test:
1. Backend: cd backend && python manage.py runserver
2. Frontend: cd frontend && ng serve
3. Register new user → dashboard → sign → see cert_pem + timestamp_token
4. Verify with cert_pem → success

**Production Next**: External CA, real TSA (freeTSA.org), HTTPS, HSM keys.

PKI + TSA added! 🎉
