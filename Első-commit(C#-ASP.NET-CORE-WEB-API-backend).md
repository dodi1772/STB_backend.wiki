# Technológiák:
## Keretrendszer: .NET 8 (ASP.NET Core Web API)

## Adatbázis & BaaS: Supabase (PostgreSQL, Supabase C# SDK)

## API Dokumentáció: Swagger / OpenAPI

## Verziókezelés: Git / GitHub

Note: az appsettings.json-ban nincsenek benne valós kulcsok, biztonsági okokból.
EZÉRT
# Setup tutorial:
Klónozd a repository-t
Lépj be az eggyel beljebbi projekt mappába: cd STB_backend/STB_backend
Inicializáld a helyi titkosítást: dotnet user-secrets init
Állítsd be a Supabase URL-t:dotnet user-secrets set "SUPABASE:URL" "igazi_url"
és key-t: dotnet user-secrets set "SUPABASE:KEY" "igazi_kulcs"