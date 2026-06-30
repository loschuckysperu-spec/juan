PANEL DE DOS IMÁGENES - VERCEL

1. Sube este ZIP a Vercel.
2. Vercel detecta package.json e instala automáticamente la única librería necesaria: mongodb.
3. No hay comando de compilación y no existe carpeta dist.
4. La página HTML está en la raíz y la API está en /api/imagenes.

API:
GET    /api/imagenes
POST   /api/imagenes
PUT    /api/imagenes?id=ID
DELETE /api/imagenes?id=ID

Cada registro contiene solamente imagen1 e imagen2.
Al editar puedes reemplazar una sola imagen o las dos.
Al eliminar se borra el registro de MongoDB y las dos imágenes de Cloudinary.

IMPORTANTE:
- El proyecto contiene credenciales privadas dentro del código del servidor.
- No lo publiques en un repositorio público.
- Si MongoDB rechaza la conexión desde Vercel, en MongoDB Atlas debes permitir acceso de red para Vercel.
