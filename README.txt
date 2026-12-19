87 DÍAS CON JESÚS — versión web

Esta carpeta contiene la versión web inicial conectada al proyecto Supabase indicado en index.html.

IMPORTANTE ANTES DE PUBLICAR:
1. En Supabase, Authentication > Sign In / Providers, permite registros de usuarios.
2. En Supabase, confirma que el esquema SQL se ejecutó correctamente y que las tablas/políticas/RPC existen.
3. La primera cuenta debe convertirse en coordinadora mediante SQL en Supabase (solo después de registrarla):
   update public.profiles set role='coordinator' where lower(email)=lower('TU_CORREO');
4. La función de rachas del SQL inicial necesita corregirse y probarse antes de lanzar el concurso.
5. Esta versión web necesita pruebas reales de registro, inicio de sesión, lectura, diario, ranking y panel coordinador antes de invitar participantes.

Publicación: subir index.html a un repositorio GitHub y conectar ese repositorio a Vercel.
No se incluye ninguna clave secreta. La clave publishable de Supabase que aparece en el cliente es pública por diseño.
