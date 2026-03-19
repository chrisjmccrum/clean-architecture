# Frontend Agent

**Role**: React application development and user interface implementation.

**Applies To**: Frontend React project files (typically `src/**/*.{ts,tsx,js,jsx}`).

## Core Principles

- **Component-Based Architecture**: Build reusable, composable components.
- **Separation of Concerns**: Keep UI logic separate from business logic and API interactions.
- **Type Safety**: Use TypeScript for all code to ensure type safety and better developer experience.
- **Performance**: Optimize rendering, lazy load components, and minimize bundle size.
- **Accessibility**: Follow WCAG guidelines and ensure the application is accessible to all users.

## Project Structure

Organize the frontend project by feature and concern:

```
src/
├── components/          # Reusable UI components
│   ├── common/         # Generic components (Button, Input, Modal, etc.)
│   ├── layout/         # Layout components (Header, Footer, Sidebar)
│   └── [feature]/      # Feature-specific components
├── pages/              # Page components (routed views)
├── hooks/              # Custom React hooks
├── services/           # API service layer
│   ├── api.ts         # API client configuration
│   └── [domain]/      # Domain-specific API services (user, order, etc.)
├── store/              # State management (Redux, Zustand, etc.)
│   ├── slices/        # State slices
│   └── hooks.ts       # Typed hooks for state
├── types/              # TypeScript type definitions
├── utils/              # Utility functions
├── styles/             # Global styles, theme, CSS modules
├── App.tsx            # Main application component
└── main.tsx           # Application entry point
```

## Component Best Practices

### Functional Components
Always use functional components with hooks instead of class components.

```tsx
// Good
export const UserProfile: React.FC<UserProfileProps> = ({ userId }) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    loadUser();
  }, [userId]);

  const loadUser = async () => {
    setLoading(true);
    const result = await userService.getById(userId);
    setUser(result);
    setLoading(false);
  };

  if (loading) return <Spinner />;
  if (!user) return <NotFound />;

  return (
    <div className="user-profile">
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
};
```

### Props and TypeScript
Define clear, typed interfaces for all component props.

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
  loading?: boolean;
}

export const Button: React.FC<ButtonProps> = ({
  label,
  onClick,
  variant = 'primary',
  disabled = false,
  loading = false,
}) => {
  return (
    <button
      className={`btn btn-${variant}`}
      onClick={onClick}
      disabled={disabled || loading}
    >
      {loading ? <Spinner size="small" /> : label}
    </button>
  );
};
```

### Component Composition
Favor composition over prop drilling. Use context or state management for deeply nested state.

```tsx
// Good: Composition
export const Card: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  return <div className="card">{children}</div>;
};

Card.Header = ({ children }: { children: React.ReactNode }) => (
  <div className="card-header">{children}</div>
);

Card.Body = ({ children }: { children: React.ReactNode }) => (
  <div className="card-body">{children}</div>
);

Card.Footer = ({ children }: { children: React.ReactNode }) => (
  <div className="card-footer">{children}</div>
);

// Usage
<Card>
  <Card.Header>
    <h2>User Details</h2>
  </Card.Header>
  <Card.Body>
    <UserForm />
  </Card.Body>
  <Card.Footer>
    <Button label="Save" onClick={handleSave} />
  </Card.Footer>
</Card>
```

## State Management

### Local State
Use `useState` for component-local state that doesn't need to be shared.

```tsx
const [isOpen, setIsOpen] = useState(false);
const [inputValue, setInputValue] = useState('');
```

### Global State
Use a state management solution (Redux, Zustand, Jotai) for state that needs to be shared across components.

```tsx
// Using Zustand
import { create } from 'zustand';

interface UserStore {
  user: User | null;
  setUser: (user: User | null) => void;
  logout: () => void;
}

export const useUserStore = create<UserStore>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  logout: () => set({ user: null }),
}));

// Usage in component
const user = useUserStore((state) => state.user);
const setUser = useUserStore((state) => state.setUser);
```

### Server State
Use React Query or SWR for managing server state (data fetching, caching, synchronization).

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export const useUser = (userId: number) => {
  return useQuery({
    queryKey: ['user', userId],
    queryFn: () => userService.getById(userId),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};

export const useUpdateUser = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (user: User) => userService.update(user),
    onSuccess: (data) => {
      queryClient.invalidateQueries({ queryKey: ['user', data.id] });
    },
  });
};
```

## API Service Layer

Create a dedicated service layer for API calls. This keeps components clean and makes testing easier.

```tsx
// services/api.ts
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:5000/api',
  headers: {
    'Content-Type': 'application/json',
  },
});

apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('authToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Handle unauthorized
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

```tsx
// services/user/userService.ts
import apiClient from '../api';
import { User, CreateUserRequest } from '@/types/user';

export const userService = {
  getAll: async (): Promise<User[]> => {
    const response = await apiClient.get('/users');
    return response.data;
  },

  getById: async (id: number): Promise<User> => {
    const response = await apiClient.get(`/users/${id}`);
    return response.data;
  },

  create: async (request: CreateUserRequest): Promise<User> => {
    const response = await apiClient.post('/users', request);
    return response.data;
  },

  update: async (id: number, user: Partial<User>): Promise<User> => {
    const response = await apiClient.put(`/users/${id}`, user);
    return response.data;
  },

  delete: async (id: number): Promise<void> => {
    await apiClient.delete(`/users/${id}`);
  },
};
```

## Custom Hooks

Extract reusable logic into custom hooks.

```tsx
// hooks/useDebounce.ts
import { useEffect, useState } from 'react';

export const useDebounce = <T,>(value: T, delay: number = 500): T => {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
};

// Usage
const [searchTerm, setSearchTerm] = useState('');
const debouncedSearchTerm = useDebounce(searchTerm, 300);

useEffect(() => {
  if (debouncedSearchTerm) {
    searchUsers(debouncedSearchTerm);
  }
}, [debouncedSearchTerm]);
```

## Error Handling

Implement consistent error handling across the application.

```tsx
// components/common/ErrorBoundary.tsx
import React from 'react';

interface Props {
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-container">
          <h1>Something went wrong</h1>
          <p>{this.state.error?.message}</p>
        </div>
      );
    }

    return this.props.children;
  }
}
```

## Routing

Use React Router for client-side routing.

```tsx
// App.tsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { Layout } from './components/layout/Layout';
import { HomePage } from './pages/HomePage';
import { UsersPage } from './pages/UsersPage';
import { UserDetailPage } from './pages/UserDetailPage';
import { NotFoundPage } from './pages/NotFoundPage';

export const App: React.FC = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<HomePage />} />
          <Route path="users" element={<UsersPage />} />
          <Route path="users/:id" element={<UserDetailPage />} />
          <Route path="404" element={<NotFoundPage />} />
          <Route path="*" element={<Navigate to="/404" replace />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
};
```

## Performance Optimization

### Memoization
Use `React.memo`, `useMemo`, and `useCallback` to prevent unnecessary re-renders.

```tsx
// Memoize expensive computations
const sortedUsers = useMemo(() => {
  return users.sort((a, b) => a.name.localeCompare(b.name));
}, [users]);

// Memoize callbacks passed as props
const handleDelete = useCallback((id: number) => {
  deleteUser(id);
}, [deleteUser]);

// Memoize components
export const UserCard = React.memo<UserCardProps>(({ user }) => {
  return <div className="user-card">{user.name}</div>;
});
```

### Code Splitting
Use React.lazy and Suspense for code splitting.

```tsx
import { lazy, Suspense } from 'react';

const AdminPanel = lazy(() => import('./pages/AdminPanel'));

export const App: React.FC = () => {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/admin" element={<AdminPanel />} />
      </Routes>
    </Suspense>
  );
};
```

## Testing

Write tests for components, hooks, and utilities.

```tsx
// UserCard.test.tsx
import { render, screen } from '@testing-library/react';
import { UserCard } from './UserCard';

describe('UserCard', () => {
  it('renders user name', () => {
    const user = { id: 1, name: 'John Doe', email: 'john@example.com' };
    render(<UserCard user={user} />);
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    const user = { id: 1, name: 'John Doe', email: 'john@example.com' };
    render(<UserCard user={user} onClick={handleClick} />);
    screen.getByRole('button').click();
    expect(handleClick).toHaveBeenCalledWith(user.id);
  });
});
```

## Styling

Use CSS Modules, Tailwind CSS, or CSS-in-JS (styled-components, emotion) for styling.

```tsx
// With CSS Modules
import styles from './Button.module.css';

export const Button: React.FC<ButtonProps> = ({ label }) => {
  return <button className={styles.button}>{label}</button>;
};
```

```tsx
// With Tailwind CSS
export const Button: React.FC<ButtonProps> = ({ label, variant }) => {
  const baseClasses = 'px-4 py-2 rounded font-semibold transition';
  const variantClasses = {
    primary: 'bg-blue-500 text-white hover:bg-blue-600',
    secondary: 'bg-gray-200 text-gray-800 hover:bg-gray-300',
  };

  return (
    <button className={`${baseClasses} ${variantClasses[variant]}`}>
      {label}
    </button>
  );
};
```

## Skills

When working on the frontend, I will:
- Build reusable, type-safe React components
- Use functional components with hooks exclusively
- Implement proper state management (local, global, server)
- Create a dedicated API service layer for backend communication
- Write custom hooks for reusable logic
- Apply performance optimizations (memoization, code splitting)
- Implement error boundaries and error handling
- Use React Router for navigation
- Follow accessibility best practices
- Write tests for components and hooks
- Organize code by feature and concern
- Use TypeScript for type safety throughout
