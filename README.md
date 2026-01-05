```
benzoon-nextjs/
├── public/                    # Static assets (images, SVGs)
├── src/
│   ├── app/                   # Next.js App Router pages
│   ├── assets/                # Static assets (images, SVGs)
│   │   ├── images/
│   │   └── svg/
│   ├── components/            # Reusable components
│   │   ├── auth/             # Authentication components
│   │   ├── page/             # Page-specific components (organized by feature)
│   │   ├── shared/           # Shared/common components
│   │   └── ui/               # shadcn/ui components
│   ├── constants/            # Constants and configuration
│   ├── data/                 # Static data files
│   ├── hooks/                # Custom React hooks
│   ├── lib/                  # Utility libraries
│   ├── redux/                # Redux store and slices
│   │   ├── features/         # Redux slices
│   │   │   ├── auth/         # Authentication slice
│   │   ├── store/            # Store configuration
│   │   └── ReduxProvider.jsx
│   ├── schema/               # Zod validation schemas
│   ├── services/             # API services (RTK Query)
│   └── utils/                # Utility functions
```

---
