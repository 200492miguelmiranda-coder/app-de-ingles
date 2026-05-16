# EngliShine — Arquitectura del Proyecto

## Stack Tecnológico

| Capa | Tecnología | Razón |
|------|-----------|-------|
| Frontend | Next.js 14 (App Router) | SSR, routing automático, performance |
| Estilos | TailwindCSS | Utility-first, dark mode, responsive |
| Estado | React Context + localStorage | Sin dependencias extra, persistencia local |
| Tipado | TypeScript | Seguridad de tipos, mejor DX |
| Iconos | Lucide React | Ligero, tree-shakeable |
| DB (futuro) | PostgreSQL + Prisma | Relacional, ORM typesafe |
| Auth (futuro) | NextAuth.js | OAuth, JWT, flexible |
| Backend (futuro) | Next.js API Routes | Mismo repo, sin servidor separado |

## Estructura de Carpetas

```
english-app/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout (providers)
│   ├── page.tsx                  # Landing page
│   ├── globals.css               # Estilos globales
│   ├── dashboard/
│   │   └── page.tsx              # Dashboard principal
│   ├── nivel/
│   │   └── [nivel]/
│   │       ├── page.tsx          # Vista del nivel
│   │       └── modulo/
│   │           └── [modulo]/
│   │               ├── page.tsx  # Redirige al primer módulo
│   │               └── leccion/
│   │                   └── [leccion]/
│   │                       └── page.tsx  # Vista de lección
│   ├── progreso/
│   │   └── page.tsx              # Dashboard de progreso
│   └── admin/
│       └── page.tsx              # Panel administrativo
│
├── components/
│   ├── layout/
│   │   └── Navbar.tsx            # Navegación principal
│   ├── ui/
│   │   ├── ProgressBar.tsx       # Barra de progreso reutilizable
│   │   └── Badge.tsx             # Etiquetas de estado
│   ├── lessons/
│   │   └── VocabularyCard.tsx    # Tarjeta de vocabulario (flip)
│   └── exercises/
│       ├── MultipleChoice.tsx    # Selección múltiple
│       ├── FillBlank.tsx         # Completar espacio
│       ├── MatchWords.tsx        # Unir palabras
│       ├── OrderSentence.tsx     # Ordenar oración
│       ├── TranslateExercise.tsx # Traducción libre
│       └── ExerciseContainer.tsx # Orquestador de ejercicios
│
├── data/
│   ├── types.ts                  # Interfaces TypeScript
│   └── lessons.ts                # Base de datos de lecciones
│
└── lib/
    ├── progress.ts               # Lógica de progreso y logros
    └── store.tsx                 # Context provider global
```

## Flujo de Datos

```
Usuario → LandingPage → setUserName → localStorage
                     ↓
              Dashboard → Lee progress de localStorage
                     ↓
         Nivel → Módulo → Lección
                     ↓
           ExerciseContainer → calcula XP
                     ↓
         completeLesson() → actualiza localStorage
                     ↓
              checkAchievements() → desbloquea logros
```

## Modelo de Datos

### UserProgress (localStorage)
```typescript
{
  userName: string
  xp: number
  streak: number
  lastActive: string (ISO date)
  completedLessons: string[]     // IDs de lecciones
  lessonScores: Record<string, number>
  unlockedAchievements: string[]
  darkMode: boolean
}
```

### Lesson (data/lessons.ts)
```typescript
{
  id: string
  content: {
    introduction: string
    vocabulary: VocabularyItem[]
    phrases: PhraseItem[]
    examples: ExampleItem[]
    tips?: string[]
    grammarNotes?: string[]
  }
  exercises: Exercise[]  // 5 tipos diferentes
  xpReward: number
}
```

## Tipos de Ejercicios

| Tipo | Componente | Descripción |
|------|-----------|-------------|
| `multiple-choice` | MultipleChoice | 4 opciones, 1 correcta |
| `fill-blank` | FillBlank | Completar oración con ___  |
| `match` | MatchWords | Unir columna izquierda ↔ derecha |
| `order` | OrderSentence | Arrastrar palabras para ordenar |
| `translate` | TranslateExercise | Traducción libre con validación flexible |

## Sistema de Progreso

- **XP**: Cada ejercicio otorga XP (5-10 pts). Lección completa = XP total
- **Racha**: Se incrementa si el usuario estudia días consecutivos
- **Logros**: 7 logros desbloqueables automáticamente
- **Niveles de usuario**: Aprendiz → Estudiante → Aventurero → Explorador → Competente → Maestro
- **Desbloqueo de lecciones**: Secuencial dentro de cada módulo

## Escalabilidad Futura

### Fase 2 — Backend real
```
- PostgreSQL con Prisma ORM
- Tabla: users (id, email, name, createdAt)
- Tabla: progress (userId, lessonId, score, completedAt)
- Tabla: achievements (userId, achievementId, unlockedAt)
- API Routes: /api/progress, /api/lessons, /api/users
```

### Fase 3 — Multi-usuario
```
- NextAuth.js con Google/Email
- Perfiles de usuario
- Rankings y comparativas
- Sincronización entre dispositivos
```

### Fase 4 — Admin CMS
```
- Editor visual de lecciones
- Upload de imágenes/ilustraciones
- Vista previa en tiempo real
- Versioning de contenido
```

## Monetización Sugerida

1. **Freemium**: Nulo gratis, Básico y Medio de pago ($4.99/mes)
2. **Pago único**: Acceso de por vida ($29.99)
3. **B2B**: Licencias para escuelas/empresas
4. **Suscripción Premium**: Sin anuncios + contenido extra + soporte prioritario
