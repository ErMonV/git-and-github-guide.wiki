# Comandos básicos de terminal

| **Acción**                      | **PowerShell**                                              | **Git Bash (Linux-like)**     | **CMD (Windows)**                  |
|--------------------------------|-------------------------------------------------------------|-------------------------------|------------------------------------|
| Mostrar directorio actual      | `Get-Location` o `pwd`                                     | `pwd`                         | `cd` *(muestra y cambia)*          |
| Cambiar directorio             | `Set-Location [ruta]` o `cd [ruta]`                        | `cd [ruta]`                   | `cd [ruta]`                        |
| Subir un nivel                 | `cd ..`                                                     | `cd ..`                       | `cd ..`                            |
| Listar archivos                | `Get-ChildItem` o `ls` *(alias)*                           | `ls`                          | `dir`                              |
| Crear directorio               | `New-Item -ItemType Directory -Name [nombre]` o `mkdir`    | `mkdir [nombre]`             | `mkdir [nombre]`                  |
| Eliminar directorio (vacío)    | `Remove-Item [nombre]`                                      | `rmdir [nombre]`             | `rmdir [nombre]`                   |
| Eliminar directorio (y contenido) | `Remove-Item [nombre] -Recurse -Force`                   | `rm -rf [nombre]`            | `rmdir /s /q [nombre]`             |
| Crear archivo vacío            | `New-Item [nombre.ext]`                                     | `touch [nombre.ext]`         | `type nul > [nombre.ext]`         |
| Eliminar archivo               | `Remove-Item [nombre]`                                      | `rm [nombre]`                | `del [nombre]`                     |
| Mover/renombrar archivo        | `Move-Item [origen] [destino]`                              | `mv [origen] [destino]`      | `move [origen] [destino]`         |
| Copiar archivo                 | `Copy-Item [origen] [destino]`                              | `cp [origen] [destino]`      | `copy [origen] [destino]`         |
| Ver contenido de archivo       | `Get-Content [nombre]` o `cat [nombre]` *(alias)*          | `cat [nombre]`               | `type [nombre]`                    |
| Buscar texto en archivos       | `Select-String "texto" [archivo]`                           | `grep "texto" [archivo]`     | `find "texto" [archivo]`          |
| Limpiar pantalla               | `Clear-Host` o `cls`                                        | `clear`                      | `cls`                              |
| Ver variables de entorno       | `Get-ChildItem env:`                                        | `printenv`                   | `set`                              |
| Historial de comandos          | `Get-History` o `history` *(alias)*                         | `history`                    | `doskey /history` *(Win 10+)*      |
