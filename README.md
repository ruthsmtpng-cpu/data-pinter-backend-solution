# 1. Instal Express dan tools
npm install express uuid
npm install -D @types/express @types/uuid ts-node

# 2. Cek tes awal (untuk melihat yang gagal)
npm test

// Di bagian atas file:
import { v4 as uuidv4 } from 'uuid';
// ...
// Di dalam method create:
const newEntity = {
    id: uuidv4(), // <-- Ganti cara pembuatan ID di sini
    ...data,
    createdAt: new Date(),
    updatedAt: new Date(),
};
// ...
