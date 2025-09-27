# Supabase Integration Setup Guide

## Prerequisites
- Supabase account (create one at https://supabase.com)
- Your SQL schema has been executed in Supabase

## Setup Instructions

### 1. Get Your Supabase Credentials

1. Go to your Supabase project dashboard
2. Navigate to Settings > API
3. Copy the following values:
   - `Project URL` (looks like: https://xxxxx.supabase.co)
   - `anon public` key (safe to use in browser)
   - `service_role` key (only for server-side operations - keep secret!)

### 2. Configure Environment Variables

Open the `.env.local` file in your project root and replace the placeholder values:

```env
NEXT_PUBLIC_SUPABASE_URL=your_project_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key_here
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
```

### 3. Enable Authentication Providers (Optional)

If you want to use OAuth providers (Google, GitHub):

1. In Supabase dashboard, go to Authentication > Providers
2. Enable desired providers:
   - **Google**: You'll need Google Cloud Console OAuth credentials
   - **GitHub**: You'll need GitHub OAuth App credentials
3. Add the redirect URL to your OAuth app: `{YOUR_SUPABASE_URL}/auth/v1/callback`

### 4. Test the Connection

1. Start your development server:
   ```bash
   npm run dev
   ```

2. Navigate to http://localhost:3001/auth

3. Try creating a new account or signing in

## File Structure

```
ai-meeting-buddy/
├── lib/
│   ├── supabase/
│   │   ├── client.ts       # Browser client
│   │   └── server.ts       # Server client
│   └── api/
│       ├── auth.ts         # Authentication functions
│       ├── meetings.ts     # Meeting CRUD operations
│       └── action-items.ts # Action items management
├── types/
│   └── database.ts         # TypeScript types for database
├── middleware.ts           # Auth middleware for protected routes
└── components/
    └── auth/
        └── auth-form.tsx   # Authentication UI component
```

## Key Features Integrated

✅ **Authentication**
- Email/password sign up and sign in
- OAuth providers (Google, GitHub)
- Protected routes with middleware
- Session management

✅ **Database Operations**
- Full CRUD operations for meetings
- Action items management
- User profiles
- Real-time subscriptions ready

✅ **Type Safety**
- Full TypeScript support
- Auto-generated database types
- Type-safe API calls

## API Usage Examples

### Create a Meeting
```typescript
import { meetingsApi } from '@/lib/api/meetings'

const meeting = await meetingsApi.createMeeting({
  title: "Q4 Sales Review",
  scheduled_start: "2024-01-15T10:00:00Z",
  scheduled_end: "2024-01-15T11:00:00Z",
  type: "sales-review",
  organization_id: "org-id-here"
})
```

### Get Action Items
```typescript
import { actionItemsApi } from '@/lib/api/action-items'

const items = await actionItemsApi.getActionItems({
  status: 'pending',
  priority: 'high'
})
```

### Update User Profile
```typescript
import { authApi } from '@/lib/api/auth'

const profile = await authApi.updateProfile(userId, {
  company: "New Company",
  timezone: "Asia/Singapore"
})
```

## Troubleshooting

### Common Issues

1. **"Invalid API key"**: Check that your environment variables are correctly set
2. **"User not found"**: Ensure Row Level Security policies are properly configured
3. **OAuth redirect issues**: Verify redirect URLs in both Supabase and OAuth provider settings

### Security Notes

- Never expose `SUPABASE_SERVICE_ROLE_KEY` to the client
- Always use Row Level Security (RLS) policies
- Validate data on both client and server side

## Next Steps

1. Customize RLS policies for your specific needs
2. Set up real-time subscriptions for live updates
3. Configure email templates in Supabase
4. Enable additional authentication methods if needed

For more information, visit the [Supabase Documentation](https://supabase.com/docs)