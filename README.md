# Access Request Excel → Template Netlify v4

## Correção v4
- `Request Type: Add` agora tem prioridade e sempre gera Onboarding.
- `Request Type: Delete` gera Offboarding.
- A aba `Application Request` padrão contém rótulos de delete mesmo em solicitações Add; esses rótulos não classificam mais como Offboarding.
- Se o Request Type estiver ausente, Offboarding automático só acontece quando houver valores reais preenchidos nos campos de transferência/OOO.

## Deploy
Arraste a pasta `access-template-netlify-v4` para o deploy manual do Netlify.
