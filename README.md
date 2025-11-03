# Next.js S3 File Upload App

A modern, responsive file upload application built with Next.js 15, TypeScript, and Tailwind CSS. Upload files directly to Amazon S3 with a beautiful, user-friendly interface featuring image previews, loading states, and drag-and-drop functionality.

## 🚀 Features

- **Modern UI**: Clean, responsive design with gradient backgrounds and card-based layout
- **File Upload**: Direct upload to AWS S3 bucket
- **Image Preview**: Automatic preview for selected image files
- **Loading States**: Visual feedback during upload process with spinner
- **Error Handling**: Comprehensive error handling with user-friendly messages
- **File Details**: Display of file name and size before upload
- **Drag & Drop**: Intuitive file selection interface
- **TypeScript**: Full type safety throughout the application

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS v4
- **Backend**: Next.js API Routes
- **Cloud Storage**: AWS S3
- **Deployment**: Optimized for Vercel

## 📁 Project Structure

```
next-s3-upload-app/
├── app/
│   ├── api/upload/
│   │   └── route.ts          # S3 upload API endpoint
│   ├── globals.css           # Global styles with Tailwind
│   ├── layout.tsx            # Root layout component
│   └── page.tsx              # Main upload page component
├── public/                   # Static assets
├── .env.local                # Environment variables (AWS credentials)
├── bucket_policy.txt         # S3 bucket policy for public access
├── next.config.ts            # Next.js configuration
├── package.json              # Dependencies and scripts
├── PROJECT_DETAILS.md        # Detailed project information
├── README.md                 # Project documentation
└── tsconfig.json             # TypeScript configuration
```

## 🏁 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- AWS Account with S3 bucket

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd next-s3-upload-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**

   Create a `.env.local` file in the root directory:
   ```
   AWS_ACCESS_KEY_ID=your_access_key
   AWS_SECRET_ACCESS_KEY_ID=your_secret_key
   AWS_REGION=your_region
   AWS_BUCKET_NAME=your_bucket_name
   ```

4. **Configure S3 Bucket**

   Apply the bucket policy from `bucket_policy.txt` to your S3 bucket to allow public read access.

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**

   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📡 API Endpoints

- `POST /api/upload`: Uploads file to S3 and returns the public URL

## 🚀 Deployment

This app is optimized for deployment on Vercel:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

## 👨‍💻 Author

**Kahaf Sameer**

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🔗 Links

- [Next.js Documentation](https://nextjs.org/docs)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Vercel Platform](https://vercel.com/)

---

Built with ❤️ using Next.js and AWS S3
