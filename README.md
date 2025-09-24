# Asomed SpA — Landing (estático)

Landing pública provisional para verificación de Twilio.

- Comunicaciones médico–paciente (SMS y llamadas).
- Sin marketing ni spam.
- Chile · RUT 77.622.354-9
- Inscritos en Medipass
- ETA del sitio completo: ~2 meses

## Estructura
```
asomed_static_ready/
├─ index.html
├─ assets/
│  └─ favicon.ico
└─ vercel.json
```

## Deploy en Vercel
1. Crear repositorio en GitHub y subir estos archivos (raíz).
2. En Vercel: **Add New → Project → Import from GitHub**.
3. Framework: **Other** (se detecta como estático).
4. Build Command: *(vacío)* · Output Directory: *(vacío)*
5. Deploy → obtendrás `https://<proyecto>.vercel.app`.

### Dominio propio (Hostinger)
- APEX (`@`) → A = `76.76.21.21`
- `www` → CNAME = `cname.vercel-dns.com`
- Verificar dominio en **Vercel → Settings → Domains** (SSL automático).

## Texto sugerido para Twilio
> Hello Twilio Team,  
> Here is our public landing page: https://asomed-spa.online (o la URL de Vercel).  
> It includes our company details (Asomed SpA, RUT 77.622.354-9), our enrollment in Medipass, and the healthcare use case (SMS + voice).  
> We kindly request lifting the temporary restrictions and enabling our Chilean number, which is essential for secure doctor–patient communication.
