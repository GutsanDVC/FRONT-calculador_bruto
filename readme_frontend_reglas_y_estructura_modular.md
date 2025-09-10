# Frontend – Reglas y Estructura por Módulos

Este documento define **reglas, convenciones y plantillas** para el frontend del proyecto. Úsalo para crear y mantener módulos consistentes en Vue 3 + TypeScript con Pinia.

---

## Alcance
- Framework: **Vue 3** (SFC con `<script setup lang="ts">`).
- Estado: **Pinia** (stores por módulo).
- Tipado: **TypeScript** obligatorio en todo el código.
- Rutas: **Vue Router** con lazy loading.
- HTTP: Repositorios por entidad, preferentemente con un **`BaseRepository`** común.

---

## Estructura por Módulos
Cada módulo debe vivir en `src/modules/ModuleName/` con la **estructura exacta**:

```
ModuleName/
├── Components/        # Componentes Vue específicos del módulo
├── Repositories/      # Clases para manejo de datos y API calls
├── Constants/         # Constantes, configuraciones y datos estáticos
├── Store/             # Stores de Pinia para gestión de estado
├── Types/             # Interfaces, tipos y enums de TypeScript
├── Views/             # Páginas/vistas principales del módulo
├── README.md          # Documentación completa del módulo
└── routes.ts          # Configuración de rutas del módulo
```

> **Regla:** No crear carpetas adicionales sin justificación. Si una carpeta nueva se repite en ≥2 módulos, evaluar moverla a `src/shared/`.

---

## Convenciones transversales
- **Nombres de archivos**
  - Componentes y Vistas: `PascalCase.vue` (p. ej., `UserForm.vue`, `SettingsPage.vue`).
  - Stores: `camelCase` terminado en `Store.ts` (p. ej., `settingsStore.ts`).
  - Repositorios: `PascalCase` terminado en `Repository.ts` (p. ej., `UserRepository.ts`).
  - Constantes: `camelCase.constants.ts` (p. ej., `settings.constants.ts`).
  - Tipos: `camelCase.types.ts` o `camelCase.interface.ts`.
  - Tests: mismo nombre + `.spec.ts` (p. ej., `UserRepository.spec.ts`).
- **Código SFC**
  - Usar `<script setup lang="ts">`.
  - Estilos scoped cuando sea específico del componente.
- **Imports**
  - Usar alias `@/` para `src/`.
  - Importaciones absolutas > relativas profundas.
- **Errores**
  - Manejar errores en repositorios (mapear a errores de dominio). No propagar `any` ni respuestas crudas del backend.
- **Accesibilidad (a11y)**
  - Etiquetas, `aria-*` cuando aplique, foco gestionado en diálogos y formularios.
- **Lint/Format**
  - ESLint + Prettier. No ignorar reglas sin comentario justificando.

---

## Detalle por Carpeta

### 📦 Components/
Contiene componentes **reutilizables del módulo**.

**Convenciones:**
- `PascalCase` (ej.: `SettingCard.vue`, `UserForm.vue`).
- Un componente por archivo.
- Documentar con JSDoc si la API es compleja.

**Ejemplo:**
```
Components/
├── SettingCard.vue
├── CreateSettingForm.vue
├── SettingCategoryTabs.vue
└── SettingValueEditor.vue
```

---

### 🗄️ Repositories/
Clases que manejan **API y datos externos**.

**Convenciones:**
- `PascalCase` terminado en `Repository`.
- Extender de `BaseRepository` cuando sea posible.
- Un repositorio por **entidad principal**.
- Métodos en `camelCase`.

**Ejemplo mínimo (`SettingsRepository.ts`):**
```ts
// src/modules/Settings/Repositories/SettingsRepository.ts
import { BaseRepository } from '@/shared/http/BaseRepository'
import type { Setting, CreateSettingPayload } from '../Types/settings.types'

export class SettingsRepository extends BaseRepository {
  async list(): Promise<Setting[]> {
    return this.get<Setting[]>('/settings')
  }

  async create(payload: CreateSettingPayload): Promise<Setting> {
    return this.post<Setting>('/settings', payload)
  }
}
```

---

### 📋 Constants/
Datos estáticos, configuraciones y constantes.

**Convenciones:**
- Archivo en `camelCase.constants.ts`.
- Constantes en `UPPER_SNAKE_CASE`.
- Agrupar por funcionalidad.

**Ejemplo:**
```ts
// src/modules/Settings/Constants/settings.constants.ts
export const SETTINGS_PAGE_SIZE = 20
export const SETTINGS_CACHE_TTL_MS = 60_000
```

---

### 🏪 Store/
Stores de **Pinia** por módulo.

**Convenciones:**
- Archivo `camelCase` terminado en `Store.ts`.
- `defineStore` con **función** (Composition API).
- Separar **state**, **getters** y **actions** claramente.
- No lógica de red en el store; delegar al **Repository**.

**Ejemplo mínimo (`settingsStore.ts`):**
```ts
// src/modules/Settings/Store/settingsStore.ts
import { defineStore } from 'pinia'
import { SettingsRepository } from '../Repositories/SettingsRepository'
import type { Setting } from '../Types/settings.types'

const repo = new SettingsRepository()

export const useSettingsStore = defineStore('settings', () => {
  // state
  const items = ref<Setting[]>([])
  const loading = ref(false)
  const error = ref<string | null>(null)

  // actions
  async function fetchAll() {
    loading.value = true
    error.value = null
    try {
      items.value = await repo.list()
    } catch (e: any) {
      error.value = e?.message ?? 'Error al cargar configuraciones'
    } finally {
      loading.value = false
    }
  }

  return { items, loading, error, fetchAll }
})
```

---

### 🏷️ Types/
Interfaces, tipos y enums.

**Convenciones:**
- Archivo `camelCase.types.ts` o `camelCase.interface.ts`.
- Interfaces y Enums en `PascalCase`.
- Tipos de unión en `PascalCase`.

**Ejemplo:**
```ts
// src/modules/Settings/Types/settings.types.ts
export interface Setting {
  id: number
  key: string
  value: string | number | boolean
  category: SettingCategory
}

export enum SettingCategory {
  General = 'GENERAL',
  Advanced = 'ADVANCED'
}

export interface CreateSettingPayload {
  key: string
  value: string | number | boolean
  category: SettingCategory
}
```

---

### 📄 Views/
Vistas/páginas del módulo.

**Convenciones:**
- `PascalCase` terminado en `Page.vue`.
- Una vista por funcionalidad principal.
- Extraer lógica compleja a **composables** (en `src/shared/composables/` o locales del módulo si aplica).

**Ejemplo mínimo (`SettingsPage.vue`):**
```vue
<!-- src/modules/Settings/Views/SettingsPage.vue -->
<template>
  <section>
    <h1>Configuraciones</h1>
    <SettingCategoryTabs />
    <SettingCard v-for="s in items" :key="s.id" :setting="s" />
  </section>
</template>

<script setup lang="ts">
import { useSettingsStore } from '../Store/settingsStore'
import SettingCard from '../Components/SettingCard.vue'
import SettingCategoryTabs from '../Components/SettingCategoryTabs.vue'

const { items, fetchAll } = useSettingsStore()
onMounted(fetchAll)
</script>
```

---

### 📖 README.md (del Módulo)
Documentación **específica** del módulo. Mantenerla al día.

**Contenido requerido (plantilla):**
```markdown
# Módulo [NombreModulo]

## Descripción

## Características Principales

## Estructura del Módulo

## API del Store

## Uso del Módulo

## Rutas del Módulo

## Ejemplos de Uso

## Componentes Principales

## Testing

## Roadmap
```

---

### 🛣️ `routes.ts`
Archivo de rutas del módulo para **Vue Router**.

**Convenciones:**
- Exportar un array `moduleNameRoutes` (kebab o camel del módulo).
- **Lazy loading** de vistas.
- `meta` descriptiva (`title`, `requiresAuth`, `permissions`, etc.).

**Ejemplo (`routes.ts`):**
```ts
// src/modules/Settings/routes.ts
import type { RouteRecordRaw } from 'vue-router'

export const settingsRoutes: RouteRecordRaw[] = [
  {
    path: '/settings',
    name: 'settings.list',
    component: () => import('./Views/SettingsPage.vue'),
    meta: { title: 'Configuraciones', requiresAuth: true }
  }
]
```

---

## Buenas Prácticas

### ✅ Hacer
1. **Seguir la estructura exacta** definida.
2. **Usar nombres descriptivos** y consistentes.
3. **Documentar interfaces complejas** con JSDoc.
4. **Separar responsabilidades** entre carpetas.
5. **Usar TypeScript** en todos los archivos.
6. **Manejo de errores** en repos y stores (mensajes útiles).
7. **Componentes reutilizables** en vez de duplicar código.

### ❌ Evitar
1. Crear carpetas adicionales **sin justificación**.
2. Mezclar responsabilidades entre carpetas.
3. Usar `any` sin razón válida.
4. Hardcodear valores que van en **Constants**.
5. Stores gigantes: **dividir por funcionalidad**.
6. Ignorar convenciones de nombres.

---

## Plantillas rápidas

### Componente con props tipadas + JSDoc
```vue
<template>
  <article class="setting-card">
    <header>{{ setting.key }}</header>
    <p>{{ setting.value }}</p>
  </article>
</template>

<script setup lang="ts">
import type { Setting } from '../Types/settings.types'

/**
 * Tarjeta simple para mostrar una configuración
 * @prop setting Configuración a visualizar
 */
const props = defineProps<{ setting: Setting }>()
</script>
```

### BaseRepository (referencia)
```ts
// src/shared/http/BaseRepository.ts
import axios from 'axios'

export class BaseRepository {
  protected http = axios.create({ baseURL: import.meta.env.VITE_API_BASE_URL })

  protected async get<T>(url: string, config?: object): Promise<T> {
    const { data } = await this.http.get<T>(url, config)
    return data
  }
  protected async post<T>(url: string, body?: unknown, config?: object): Promise<T> {
    const { data } = await this.http.post<T>(url, body, config)
    return data
  }
  // put/patch/delete según necesidad
}
```

---

## Checklist de Revisión (por módulo)
- [ ] Estructura de carpetas **cumple** con el estándar.
- [ ] `routes.ts` exporta `[moduleName]Routes` con lazy loading.
- [ ] Store en `Store/` sin llamadas directas a `fetch`; usa Repository.
- [ ] Tipos en `Types/` y **sin `any`** injustificado.
- [ ] Constantes en `Constants/` y no hardcodeadas en vistas.
- [ ] Componentes en `Components/` con props tipadas y, si complejos, JSDoc.
- [ ] README del módulo actualizado con la plantilla mínima.
- [ ] Tests básicos presentes (al menos repositorio o store crítico).

---

## Notas finales
- Si necesitas romper una regla, **documenta el motivo** en el README del módulo.
- Si una convención no cubre tu caso, **propón la mejora** antes de implementarla en varios módulos.

