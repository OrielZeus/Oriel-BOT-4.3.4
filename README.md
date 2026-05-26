# HB elmer 4.3.4

Guia simple para levantar HonorBuddy en World of Warcraft Cataclysm 4.3.4.

Esta carpeta esta pensada como una version completa y funcional para WoW 4.3.4. La base es HonorBuddy 2.0.0.5999, con perfiles, plugins, meshes y configuraciones recuperadas de instalaciones anteriores.

## Idea principal

Piensa en esto como tres piezas:

1. WoW 4.3.4 abre el juego.
2. Auth.exe permite que HonorBuddy pase la pantalla de login local.
3. Honorbuddy.exe carga el bot, el perfil y los plugins.

Si una pieza falta, todo se queda a medias.

## Regla importante del cliente WoW

Usa un cliente WoW 4.3.4 limpio, oficial y sin modificaciones raras.

Evita mezclarlo con clientes editados, launchers extra?os, parches incompletos o archivos de otra expansion. HonorBuddy 4.3.4 necesita engancharse al proceso correcto de WoW. Si el cliente esta modificado, puede crashear, no enganchar, o quedarse en login.

## Orden correcto para abrir todo

Hazlo en este orden:

1. Abre WoW 4.3.4.
2. Entra con tu cuenta o deja el personaje listo, segun como uses HBRelog.
3. Abre el auth local:

```text
D:\HB elmer\HB elmer 4.3.4\Auth\Auth.exe
```

4. Deja esa ventana abierta. Debe decir algo parecido a Buddy Auth emu.
5. Abre HonorBuddy:

```text
D:\HB elmer\HB elmer 4.3.4\Honorbuddy.exe
```

6. Si aparece login de HonorBuddy, usa:

```text
Usuario: admin
Password: admin
```

7. Elige bot, perfil y plugins.
8. Presiona Start.

## Hosts de Windows

El auth local funciona porque HonorBuddy intenta hablar con BuddyAuth, pero esas direcciones se mandan a tu propia PC.

El archivo de ejemplo esta aqui:

```text
D:\HB elmer\HB elmer 4.3.4\Auth\hosts
```

Debe contener:

```text
127.0.0.1 auth3.buddyauth.com
127.0.0.1 auth2.buddyauth.com
127.0.0.1 www.buddyauth.com
```

Esas lineas normalmente deben estar tambien en:

```text
C:\Windows\System32\drivers\etc\hosts
```

Si HonorBuddy no reconoce el login local, revisa esto primero:

1. Auth.exe esta abierto.
2. Las lineas de hosts existen.
3. Honorbuddy.exe se abrio despues de Auth.exe.
4. No hay otro programa usando el mismo auth local.

## HBRelog

HBRelog sirve para guardar cuentas, personajes y rutas. No es obligatorio para probar manualmente, pero ayuda cuando quieres automatizar.

Ruta:

```text
D:\HB elmer\HB elmer 4.3.4\HBRelog\HBRelog.exe
```

En HBRelog normalmente configuras:

- Account: cuenta de WoW.
- Password: password de WoW.
- Realm: reino.
- Character: personaje.
- WoW Path: ruta a Wow.exe.
- Honorbuddy Path: ruta a Honorbuddy.exe.
- Bot: tipo de bot que quieres usar.
- Profile Path: perfil XML que va a cargar.

Para esta version, Honorbuddy Path debe ser:

```text
D:\HB elmer\HB elmer 4.3.4\Honorbuddy.exe
```

Si HBRelog no lanza bien WoW, hazlo manual: abre WoW, abre Auth.exe, abre Honorbuddy.exe.

## Configuracion actual de Elmerus

Elmerus es mago frost, elfo de sangre, nivel 1.

Custom Class:

```text
Singular
```

Bot:

```text
Questing
```

Profile Path inicial:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles\1-85 Questing Profile Pack\Classic\[H - Quest] 1-58 [Kick]\[H - Quest] 1-12 [Kick]\[H - Quest] 1-5 Blood Elf [Kick].xml
```

Honorbuddy Path:

```text
D:\HB elmer\HB elmer 4.3.4\Honorbuddy.exe
```

Settings creados para Elmerus:

```text
D:\HB elmer\HB elmer 4.3.4\Settings\LevelbotSettings_Elmerus.xml
D:\HB elmer\HB elmer 4.3.4\Settings\SingularSettings_Elmerus_Mage.xml
```

Para nivel 1, montura esta desactivada. Esto es normal.

## Cadena simple para subir Elmerus

Para un elfo de sangre horda:

1. Nivel 1 a 5:

```text
Classic\[H - Quest] 1-58 [Kick]\[H - Quest] 1-12 [Kick]\[H - Quest] 1-5 Blood Elf [Kick].xml
```

2. Nivel 5 a 12, si el perfil no cambia solo:

```text
Classic\[H - Quest] 1-58 [Kick]\[H - Quest] 1-12 [Kick]\[H - Quest] 5-12 Durotar [Kick].xml
```

Nota: aunque sea elfo de sangre, algunos perfiles de Kick mueven al personaje a zonas comunes de la Horda. Si el perfil se atasca, carga manualmente el siguiente XML.

3. Nivel 12 a 58:

```text
Classic\[H - Quest] 1-58 [Kick]\[H - Quest] 12-58 K-EK [Kick].xml
```

4. Nivel 58 a 70:

```text
BC\[Fly][H - Quest] BC 58-70 [Kick].xml
```

5. Nivel 68 a 80:

```text
LK\[Fly][H - Quest] LK 68-80 [Kick] - R.xml
```

6. Nivel 80 a 85:

Usa perfiles de Cata:

```text
Cata\[Fly][N - Quest] Hyjal 80-82 [Kick].xml
Cata\[Fly][N - Quest] Deepholm 82-84 [Kick].xml
Cata\[Fly][N - Quest] Uldum 83-85 [Kick].xml
Cata\[Fly][H - Quest] Twilight Highlands 84-85 [Kick].xml
```

## Donde estan los perfiles

Perfiles principales:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles
```

Questing 1-85:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles\1-85 Questing Profile Pack
```

Tiene 158 XML separados en:

- Classic: niveles bajos y mundo antiguo.
- BC: Terrallende.
- LK: Rasganorte.
- Cata: Hyjal, Deepholm, Uldum, Twilight Highlands.
- GoTo: perfiles para moverse entre mapas o portales.
- Holiday: eventos como Children's Week, Fire Festival, Hallow's End.
- Professions: algunos perfiles de profesiones.
- Reputation: reputaciones de Classic, BC, LK y Cata.

Grinding:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles\1-85 Grinding Profile Pack
```

Tiene 22 XML. Sirve para matar mobs y subir o farmear de forma mas simple que Questing.

DungeonBuddy:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles\DungeonBuddy
```

Tiene 116 XML de dungeons. Se usa con DungeonBuddy cuando quieres hacer mazmorras.

BGBuddy:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles\BGBuddy
```

Tiene 8 XML de campos de batalla.

Gathering y farming:

```text
D:\HB elmer\HB elmer 4.3.4\Bots\Profiles
```

Tiene 68 XML. Ahi estan perfiles de hierbas y mineria para Gatherbuddy2, por ejemplo:

- Herb and Mining 1-300.
- Ground Herb and Mining.
- Deepholm.
- Hyjal.
- Twilight Highlands.
- Uldum.
- Vashj'ir.

## Tipos de bots que tenemos

Bots internos que aparecen dentro de HonorBuddy segun logs y version:

- Questing: hace misiones usando perfiles XML.
- Grind Bot: mata mobs en zonas de grinding.
- Gatherbuddy2: farmea hierbas y minerales.
- BGBuddy: campos de batalla.
- DungeonBuddy / InstanceBuddy: mazmorras.
- Mixed Mode: mezcla dos modos, por ejemplo questing y battlegrounds.
- PartyBot: seguir o apoyar grupo.
- Combat Bot: combate manual con rutina.
- ArchaeologyBuddy: arqueologia.
- ProfessionBuddy: profesiones y rutinas complejas.

Bots adicionales en la carpeta Bots:

```text
D:\HB elmer\HB elmer 4.3.4\Bots
```

- Auto Angler 2: pesca automatica.
- MrFishIt: pesca.
- LazyRaider: combate asistido para raids/dungeons.
- ProfessionBuddy: profesiones.
- Profiles: perfiles extra de gathering.

## Como configurar Questing

Usa esto para subir de nivel con misiones.

1. Abre HonorBuddy.
2. Custom Class: Singular.
3. Bot: Questing.
4. Profile Path: selecciona un XML de `1-85 Questing Profile Pack`.
5. Start.

Cambia de perfil cuando:

- El personaje ya paso el nivel del perfil.
- El perfil se queda parado mucho tiempo.
- El bot pide otro perfil.
- Cambias de expansion o continente.

## Como configurar Grinding

Usa esto cuando quieres matar mobs y no seguir misiones.

1. Bot: Grind Bot.
2. Profile Path: un XML de `1-85 Grinding Profile Pack`.
3. Activa Loot Mobs si quieres botin.
4. Activa Skin Mobs solo si tienes Desuello.
5. Start.

Grinding es mas simple, pero menos inteligente que Questing.

## Como configurar farming de hierbas/mineria

Usa esto para Gatherbuddy2.

1. Aprende Herbalism y/o Mining en el juego.
2. Compra o lleva herramientas necesarias si aplica.
3. Bot: Gatherbuddy2.
4. Profile Path: un XML de `Bots\Profiles`.
5. Si el personaje no vuela, usa perfiles ground.
6. Si el personaje vuela, usa perfiles GB2 o flying.
7. Start.

Consejo: no uses perfiles de zonas altas con personaje bajo. Primero aprende la profesion y ten nivel suficiente para sobrevivir.

## Como configurar pesca

Hay dos bots de pesca:

```text
D:\HB elmer\HB elmer 4.3.4\Bots\Auto Angler 2
D:\HB elmer\HB elmer 4.3.4\Bots\MrFishIt
```

Pasos:

1. Aprende Fishing en el juego.
2. Compra una cana de pescar.
3. Pon la cana equipada si el bot lo necesita.
4. Elige Auto Angler 2 o MrFishIt como bot.
5. Usa un perfil de pesca si el bot lo pide.
6. Start.

Si no pesca, revisa:

- Tienes Fishing aprendido.
- Tienes cana equipada o en bolsa.
- Estas cerca del agua.
- El bot elegido carga sin errores.

## Plugins disponibles

Ruta:

```text
D:\HB elmer\HB elmer 4.3.4\Plugins
```

Plugins instalados:

- Anti Drown: ayuda a evitar morir ahogado.
- Auction: funciones relacionadas a subasta.
- AutoEquip2: equipa mejores items automaticamente.
- DrinkPotions: usa pociones.
- ItemForAuraQuesthelper: ayuda con items de misiones.
- MrItemRemover: remueve basura o items segun configuracion.
- ProfileHelper: ayuda a perfiles.
- Quest Helpers: helpers para misiones.
- Talented: talentos automaticos.
- TidyBags: orden/limpieza de bolsas.

Para questing de nivel bajo recomiendo activar:

- AutoEquip2.
- Talented, si tienes build configurada.
- ItemForAuraQuesthelper.
- ProfileHelper.
- Quest Helpers.
- Anti Drown.

No actives todo porque si un plugin falla, puede romper el arranque. Activa poco a poco.

## Talented

Talented sirve para poner talentos automaticamente.

Ruta de builds:

```text
D:\HB elmer\HB elmer 4.3.4\Plugins\Talented\Talent Builds
```

Para Elmerus mago frost, busca build de Mage Frost si existe. Si no existe o no estas seguro, deja Talented apagado hasta nivel 10 y configura talentos manualmente.

## AutoEquip2

AutoEquip2 sirve para equipar mejores items.

Para nivel 1 a 20 normalmente conviene activarlo. Si equipa algo raro, revisa su configuracion o desactivalo temporalmente.

## Quest Behaviors

Ruta:

```text
D:\HB elmer\HB elmer 4.3.4\Quest Behaviors
```

Carpetas actuales:

- ArgentTournament.
- ButtonPress.
- DeathknightStart.
- Misc.
- MountHyjal.
- Vehicles.

Estos archivos son importantes para Questing. No los borres. Algunos perfiles dependen de ellos para usar vehiculos, botones especiales o misiones raras.

## Mapas y meshes

Los mapas/meshes estan principalmente en:

```text
D:\HB elmer\HB elmer 4.3.4\Auth\Mesh\HB2
```

Ahi aparecen mapas como:

- Azeroth.
- Kalimdor.
- Northrend.
- Expansion01.
- Uldum.
- MountHyjal.
- Deephome.
- Dungeons y raids.

Si el bot dice que no puede navegar, revisa que esta carpeta exista y que el auth local este abierto.

## Que cambiar segun nivel

Nivel 1 a 5:

- Questing.
- Perfil de raza inicial.
- Sin montura.
- AutoEquip2 opcional.

Nivel 5 a 12:

- Questing.
- Perfil 5-12 de faccion o zona.
- Sin montura.

Nivel 12 a 20:

- Questing 12-58.
- Entrenar habilidades manualmente si el trainer automatico falla.

Nivel 20+:

- Puedes activar montura si el servidor la permite.
- Revisa MountName si el bot no monta.

Nivel 58+:

- Cambiar a BC.
- Verifica que el personaje puede llegar a Terrallende.

Nivel 68+:

- Cambiar a LK / Rasganorte.

Nivel 80+:

- Cambiar a Cata.
- Hyjal suele ser buen inicio.

## Problemas comunes

HonorBuddy pide login:

- Abre Auth.exe primero.
- Usa admin/admin.
- Revisa hosts.

HonorBuddy no detecta WoW:

- Abre WoW 4.3.4 limpio.
- Ejecuta HonorBuddy despues de entrar al personaje.
- Usa la misma arquitectura esperada por la version.

El bot no se mueve:

- Revisa Profile Path.
- Revisa meshes en Auth\Mesh\HB2.
- Revisa que no este en una zona que el perfil no cubre.

El bot no usa spells bien:

- Custom Class debe ser Singular.
- Revisa que el personaje sea la clase correcta.
- Para Elmerus: Mage Frost.

El bot no equipa items:

- Activa AutoEquip2.
- Revisa configuracion de AutoEquip2.

El bot no pone talentos:

- Activa Talented.
- Revisa que exista build de tu clase/spec.
- Si falla, pon talentos manualmente.

## Archivos preservados

La carpeta:

```text
D:\HB elmer\HB elmer 4.3.4\_preserved_from_HB_5883
```

contiene configuraciones y logs antiguos recuperados de otra instalacion. No estan activos directamente, pero sirven como referencia.

## Resumen rapido para Elmerus

Abre en este orden:

1. WoW 4.3.4 limpio.
2. `Auth\Auth.exe`.
3. `Honorbuddy.exe`.
4. Login `admin/admin`.
5. Custom Class `Singular`.
6. Bot `Questing`.
7. Perfil Blood Elf 1-5.
8. Start.

Perfil de Elmerus:

```text
D:\HB elmer\HB elmer 4.3.4\Default Profiles\1-85 Questing Profile Pack\Classic\[H - Quest] 1-58 [Kick]\[H - Quest] 1-12 [Kick]\[H - Quest] 1-5 Blood Elf [Kick].xml
```
