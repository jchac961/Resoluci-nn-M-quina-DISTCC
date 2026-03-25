# Resoluci-nn-M-quina-DISTCC

# Reconocimiento

Abrimos nuestra máquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 225838" src="https://github.com/user-attachments/assets/6216aa38-7b10-4971-807c-ca9bd3d11c77" />

Una vez la máquina vulnerable esta corriendo, procedimos a realizar un escaneo de puertos utilizando la herramienta **nmap** y de paso pedimos verificar la versión de los servicios que se encuentren ejecutando en dichos puertos

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 225950" src="https://github.com/user-attachments/assets/7dc2ad12-0fd6-427b-bb36-9f55fcb132e6" />

Investigue un poco si este servicio tenia alguna vulnerabilidad y en efecto tenia 2una vulnerabilidad que permitia ejecutr codigo remoto

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 230231" src="https://github.com/user-attachments/assets/a789f9ab-7cf5-4f55-ab62-7d8b53433e6e" />

Luego de esto procedimos a abrir la herramienta msfconsole y buscamos algun exploit que tuviera dicho servicio y encontramos uno, asi que procedimos a su utilización

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 230630" src="https://github.com/user-attachments/assets/8e0f7ad6-3686-4f0c-9364-299275634ca7" />

Configure todos los parametros solicitados por la herramienta y nos dio un error luego de ejecutarlo

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 230701" src="https://github.com/user-attachments/assets/d67a3497-860f-45b4-94b6-ee64c406a481" />

Nos percatamos que habiamos configurado mal el LHOST asi que lo corregimos o volvimos a ejecutar el exploit, en este caso permitiendonos obtener acceso al equipo

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 232043" src="https://github.com/user-attachments/assets/9ced4aef-7e9b-47e1-aa67-299d27cdfddb" />

Intentamos abrir algunas carpetas sin obtener acceso alguno

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 232208" src="https://github.com/user-attachments/assets/d07e655d-9914-4bee-9a21-756fc4a86311" />

Luego de esto listamos los binarios a ver si encontrabamos alguno que fuera vulnerable o mal configurado, y encontramos dos uno llamado **base32** y el otro llamado **tar** 

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 232256" src="https://github.com/user-attachments/assets/c9ecec5a-b908-4ecc-b7c9-efd14057cddf" />

Intentamos con algunos pasos que encontramos luego de investigar un poco por internet pero no obtuvimos nada que nos ayudara a escalar privilegios

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 232341" src="https://github.com/user-attachments/assets/7bc56fd9-b12c-4f4c-a6cc-01219bf0c65b" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 232433" src="https://github.com/user-attachments/assets/f219e6ce-faf8-4e5f-8fa6-8bd18cb17add" />

Luego investigando un poco sobre el binario base32 pudimos obtener información el cual utilizando un comando podriamos visualizar el contenido de los archivos as asi que procedimos a utilizarlo y obtuvimos la flag.txt

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 233347" src="https://github.com/user-attachments/assets/34d0038b-7971-4cbc-a8e1-dbffb559f3ce" />

A pesar de haber obtenido la flag continuamos en busqueda de poder obtener acceso como root a la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-22 234021" src="https://github.com/user-attachments/assets/ffb5714a-0550-47ce-ace1-09efcd7a2607" />

Listamos el contenido de la carpeta shadow que contiene las contraseñas de distintos usuarios cifradas

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-23 212659" src="https://github.com/user-attachments/assets/28ffc61b-503c-4702-9768-9453395b5cd3" />

Cambiamos la contraseña del usuario root

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-23 214537" src="https://github.com/user-attachments/assets/42db8a48-ffa2-4993-89fe-9e6e9b843dba" />

Intentamos escalar privilegios utilizando el comando **su root** y obtuvimos acceso

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-23 214537" src="https://github.com/user-attachments/assets/d49e9cbd-8805-425a-bffc-dcce660a67fc" />

Listamos los archivos y obtuvimos la flag.txt

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-23 214624" src="https://github.com/user-attachments/assets/fd4df1eb-9015-40c6-b002-8bf68f315bf5" />

Y asi explotamos esta maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-03-23 214644" src="https://github.com/user-attachments/assets/6107a6b6-13de-4b51-9b89-ae5d3cd1f845" />

