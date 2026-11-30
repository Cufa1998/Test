# Lab TMAS: dos carpetas para probar el escaneo

```
secrets-demo/   -> secretos FALSOS   (se escanea con -S, solo secretos)
vuln-demo/      -> dependencias viejas (se escanea con -V, solo vulnerabilidades)
.github/workflows/tmas-scan.yml  -> workflow con los dos escaneos
```

## Como usarlo

1. Copia `secrets-demo/`, `vuln-demo/` y `.github/workflows/tmas-scan.yml` a la raiz de tu repo.
2. En `tmas-scan.yml` cambia `--region=us-east-1` por la region de tu consola de Vision One (en los dos pasos).
3. Verifica que exista el secret `TMAS_API_KEY` con una API key valida de Vision One
   (rol con permiso "Run artifact scan", creada en la misma region).
4. Hace push y mira el job: cada escaneo tiene su paso y su "TMAS Scan Report".

## Si GitHub rechaza el push (push protection)

Los secretos son falsos, pero tienen formato real y GitHub puede bloquearlos.
Opciones: usa el link que te da GitHub para permitir el push marcandolos como
falsos / usados en tests, o borra el archivo que te senale (por ejemplo
`secrets-demo/deploy.sh` o `secrets-demo/keys/fake_private_key.pem`).

## Despues del lab

Borra `secrets-demo/` y `vuln-demo/` del repo. Nunca subas credenciales reales.
