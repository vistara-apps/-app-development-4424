# PhotoQuote AI

Generate professional estimates from job site photos in minutes using AI-powered analysis.

## Features

- 📸 **AI Photo Analysis** - Upload job site photos and get automatic material and labor estimates
- 📄 **Professional Estimates** - Generate branded PDF quotes with your company logo
- 📧 **Client Communication** - Send estimates directly to clients and track their status
- 📊 **Project Management** - Organize and track multiple projects in one dashboard
- 🎨 **Custom Branding** - Add your company logo and information to estimates

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Supabase account (for backend services)
- OpenRouter API key (for AI analysis)

### Installation

1. Clone the repository and install dependencies:

```bash
npm install
```

2. Set up environment variables:

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

Required environment variables:
- `VITE_SUPABASE_URL` - Your Supabase project URL
- `VITE_SUPABASE_ANON_KEY` - Your Supabase anon key
- `VITE_OPENAI_API_KEY` - Your OpenRouter API key

### Database Setup

Create the following tables in your Supabase database:

```sql
-- Users table
CREATE TABLE users (
  user_id UUID PRIMARY KEY REFERENCES auth.users(id),
  email TEXT NOT NULL,
  company_name TEXT,
  logo_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Projects table
CREATE TABLE projects (
  project_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(user_id),
  client_name TEXT NOT NULL,
  client_email TEXT,
  job_site_address TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'draft',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Estimates table
CREATE TABLE estimates (
  estimate_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID NOT NULL REFERENCES projects(project_id),
  estimate_name TEXT NOT NULL,
  materials JSONB,
  labor_hours INTEGER DEFAULT 0,
  labor_cost DECIMAL(10,2) DEFAULT 0,
  total_cost DECIMAL(10,2) DEFAULT 0,
  ai_analysis JSONB,
  status TEXT DEFAULT 'draft',
  sent_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE estimates ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view own profile" ON users FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can update own profile" ON users FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can insert own profile" ON users FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can view own projects" ON projects FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can insert own projects" ON projects FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update own projects" ON projects FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete own projects" ON projects FOR DELETE USING (auth.uid() = user_id);

CREATE POLICY "Users can view estimates for own projects" ON estimates FOR SELECT USING (
  EXISTS (SELECT 1 FROM projects WHERE projects.project_id = estimates.project_id AND projects.user_id = auth.uid())
);
CREATE POLICY "Users can insert estimates for own projects" ON estimates FOR INSERT WITH CHECK (
  EXISTS (SELECT 1 FROM projects WHERE projects.project_id = estimates.project_id AND projects.user_id = auth.uid())
);
CREATE POLICY "Users can update estimates for own projects" ON estimates FOR UPDATE USING (
  EXISTS (SELECT 1 FROM projects WHERE projects.project_id = estimates.project_id AND projects.user_id = auth.uid())
);
CREATE POLICY "Users can delete estimates for own projects" ON estimates FOR DELETE USING (
  EXISTS (SELECT 1 FROM projects WHERE projects.project_id = estimates.project_id AND projects.user_id = auth.uid())
);
```

### Storage Setup

Create storage buckets in Supabase:

```sql
-- Create storage buckets
INSERT INTO storage.buckets (id, name, public) VALUES ('project-images', 'project-images', true);
INSERT INTO storage.buckets (id, name, public) VALUES ('user-assets', 'user-assets', true);

-- Create storage policies
CREATE POLICY "Users can upload project images" ON storage.objects FOR INSERT WITH CHECK (
  bucket_id = 'project-images' AND auth.role() = 'authenticated'
);

CREATE POLICY "Users can view project images" ON storage.objects FOR SELECT USING (
  bucket_id = 'project-images'
);

CREATE POLICY "Users can upload user assets" ON storage.objects FOR INSERT WITH CHECK (
  bucket_id = 'user-assets' AND auth.role() = 'authenticated'
);

CREATE POLICY "Users can view user assets" ON storage.objects FOR SELECT USING (
  bucket_id = 'user-assets'
);
```

### Development

Start the development server:

```bash
npm run dev
```

## Tech Stack

- **Frontend**: React + Vite + Tailwind CSS
- **Backend**: Supabase (PostgreSQL + Auth + Storage)
- **AI**: OpenAI GPT-4 Vision (via OpenRouter)
- **PDF Generation**: jsPDF
- **File Upload**: React Dropzone

## Architecture

The app follows a modern JAMstack architecture:

- **React** for the frontend with component-based architecture
- **Supabase** for backend services (database, auth, file storage)
- **OpenAI API** for AI-powered photo analysis
- **Tailwind CSS** for styling with a custom design system
- **React Router** for client-side routing

## License

MIT License - see LICENSE file for details.