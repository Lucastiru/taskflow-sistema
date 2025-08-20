# Sistema de Design - Organização Diária

## Paleta de Cores

### Cores Primárias
- **Azul Principal**: #3B82F6 (Blue-500)
- **Azul Escuro**: #1E40AF (Blue-800)
- **Azul Claro**: #DBEAFE (Blue-100)

### Cores Secundárias
- **Roxo**: #8B5CF6 (Purple-500)
- **Verde**: #10B981 (Emerald-500)
- **Amarelo**: #F59E0B (Amber-500)
- **Rosa**: #EC4899 (Pink-500)

### Cores Neutras
- **Cinza Escuro**: #1F2937 (Gray-800) - Texto principal
- **Cinza Médio**: #6B7280 (Gray-500) - Texto secundário
- **Cinza Claro**: #F3F4F6 (Gray-100) - Background
- **Branco**: #FFFFFF
- **Preto**: #000000

### Cores de Status
- **Sucesso**: #10B981 (Emerald-500)
- **Aviso**: #F59E0B (Amber-500)
- **Erro**: #EF4444 (Red-500)
- **Info**: #3B82F6 (Blue-500)

## Tipografia

### Fonte Principal
- **Família**: Inter (Google Fonts)
- **Fallback**: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif

### Hierarquia Tipográfica
- **H1 (Título Principal)**: 32px, Bold (700)
- **H2 (Subtítulo)**: 24px, Bold (700)
- **H3 (Seção)**: 20px, Semibold (600)
- **H4 (Card Title)**: 18px, Semibold (600)
- **Body Large**: 16px, Regular (400)
- **Body**: 14px, Regular (400)
- **Small**: 12px, Regular (400)
- **Caption**: 10px, Regular (400)

## Componentes Base

### Cards
- **Background**: Branco (#FFFFFF)
- **Border Radius**: 12px
- **Shadow**: 0 4px 6px -1px rgba(0, 0, 0, 0.1)
- **Padding**: 24px
- **Border**: Nenhuma

### Botões
#### Primário
- **Background**: #3B82F6
- **Text**: Branco
- **Border Radius**: 8px
- **Padding**: 12px 24px
- **Hover**: #2563EB

#### Secundário
- **Background**: Transparente
- **Text**: #3B82F6
- **Border**: 1px solid #3B82F6
- **Border Radius**: 8px
- **Padding**: 12px 24px
- **Hover**: Background #F3F4F6

### Inputs
- **Background**: Branco
- **Border**: 1px solid #D1D5DB
- **Border Radius**: 8px
- **Padding**: 12px 16px
- **Focus**: Border #3B82F6, Shadow 0 0 0 3px rgba(59, 130, 246, 0.1)

### Status Tags
- **Pendente**: Background #FEF3C7, Text #92400E
- **Em Andamento**: Background #DBEAFE, Text #1E40AF
- **Revisão**: Background #FDE68A, Text #92400E
- **Concluída**: Background #D1FAE5, Text #065F46

## Layout

### Grid System
- **Container Max Width**: 1200px
- **Gutter**: 24px
- **Columns**: 12 colunas
- **Breakpoints**:
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

### Spacing Scale
- **xs**: 4px
- **sm**: 8px
- **md**: 16px
- **lg**: 24px
- **xl**: 32px
- **2xl**: 48px
- **3xl**: 64px

## Iconografia
- **Biblioteca**: Heroicons (Outline e Solid)
- **Tamanho Padrão**: 20px
- **Tamanho Pequeno**: 16px
- **Tamanho Grande**: 24px

## Animações
- **Duração**: 200ms (rápida), 300ms (padrão), 500ms (lenta)
- **Easing**: ease-in-out
- **Hover Effects**: Transform scale(1.02), opacity changes
- **Loading**: Skeleton screens com shimmer effect

