# College Complaint Management System

A modern, secure, and efficient web-based platform for managing student complaints in colleges. Built with **React**, **Vite**, and **Tailwind CSS**.

## 📋 Project Overview

The College Complaint Management System is a dual-role application that allows:
- **Students** to submit, track, and view their complaints
- **Administrators** to manage, review, and resolve student complaints

This system provides a streamlined workflow for institutional complaint handling with real-time status updates and secure user authentication.

---

## ✨ Key Features

### Student Dashboard
- **Submit Complaints**: Easy-to-use form for submitting new complaints
- **Track Complaints**: View all submitted complaints with current status
- **Real-time Updates**: Receive instant notifications on complaint status changes
- **Secure Access**: Login with email verification

### Administrator Dashboard
- **Complaint Management**: View all complaints from across the institution
- **Status Updates**: Update complaint status (Pending, In Progress, Resolved)
- **Complaint Details**: Access full complaint information and student details
- **Analytics**: Monitor complaint trends and resolution metrics

### General Features
- **Authentication**: Separate login portals for students and administrators
- **Local Storage**: Persistent data storage across sessions
- **Responsive Design**: Mobile-friendly interface using Tailwind CSS
- **Toast Notifications**: User-friendly feedback messages
- **Loading States**: Smooth loading indicators during operations

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React** | Frontend framework for building UI components |
| **Vite** | Fast build tool and development server |
| **Tailwind CSS** | Utility-first CSS framework for styling |
| **React Router DOM** | Client-side routing for navigation |
| **Lucide React** | Icon library for UI elements |
| **React Hot Toast** | Toast notification system |
| **UUID** | Unique ID generation for users and complaints |
| **PostCSS** | CSS transformation tool |

---

## 📁 Project Structure

```
react-complaint-final/
├── src/
│   ├── App.jsx                 # Main application component with state management
│   ├── Home.jsx                # Home page, student login, and admin login views
│   ├── StudentDashboard.jsx    # Student interface for submitting and viewing complaints
│   ├── AdminDashboard.jsx      # Admin interface for managing complaints
│   ├── ComplaintModal.jsx      # Modal component for complaint details
│   ├── Sidebar.jsx             # Sidebar navigation component
│   ├── main.jsx                # React DOM entry point
│   ├── index.css               # Global styles
│   └── assets/                 # Static assets
├── public/
│   └── index.html              # HTML entry point
├── package.json                # Project dependencies and scripts
├── vite.config.js              # Vite configuration
├── tailwind.config.js          # Tailwind CSS configuration
├── postcss.config.js           # PostCSS configuration
├── output_test.css             # Test CSS file
└── README.md                   # This file
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository** (if applicable)
   ```bash
   git clone <repository-url>
   cd react-complaint-final
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will open at `http://localhost:5173` (or another available port)

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `dist/` folder.

### Preview Production Build

```bash
npm run preview
```

---

## 📖 Usage Guide

### For Students

1. **Access the Portal**
   - Navigate to the home page and click "Student Sign In"

2. **Create an Account**
   - Enter your name, email, and password
   - Click "Login to Dashboard"

3. **Submit a Complaint**
   - Click "Add New Complaint" button
   - Fill in the complaint details (category, description, priority)
   - Submit the form

4. **Track Complaints**
   - View all your submitted complaints in the dashboard
   - Check the real-time status of each complaint
   - See complaint submission date and last update

### For Administrators

1. **Access Admin Panel**
   - Click "Admin Access" on the home page
   - Use admin credentials to login

2. **View All Complaints**
   - Access the admin dashboard showing all student complaints
   - Filter by status or student

3. **Update Complaint Status**
   - Select a complaint from the list
   - Update the status (Pending → In Progress → Resolved)
   - Changes are immediately reflected in the student's dashboard

---

## 🔐 Data Management

- **LocalStorage**: All data is stored in browser's localStorage
- **User Data**: Stored with unique IDs and role information
- **Complaints**: Associated with student email and maintained with timestamps
- **Persistence**: Data persists across browser sessions

---

## 🎨 Styling

The application uses **Tailwind CSS** for a modern, responsive design with:
- Custom color schemes
- Responsive grid layouts
- Smooth animations and transitions
- Dark mode compatible components

---

## 📦 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build optimized production bundle |
| `npm run lint` | Run ESLint for code quality checks |
| `npm run preview` | Preview the production build locally |

---

## 🔄 Application Flow

```
Home Page
  ├── Student Login → Student Dashboard → Submit/View Complaints
  └── Admin Login → Admin Dashboard → Manage Complaints
```

---

## 📝 Notes

- **Authentication**: Currently uses simple email/password validation (no backend)
- **Data Storage**: Uses browser localStorage (client-side only)
- **Production Ready**: For production use, implement:
  - Backend API with proper authentication
  - Database for persistent storage
  - Email notifications
  - Security measures (HTTPS, CSRF protection)

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Port 5173 already in use | Vite will automatically use next available port |
| Data not persisting | Check browser localStorage is enabled |
| Styles not loading | Clear browser cache and rebuild with `npm run build` |

---

## 👨‍💻 Development

### Code Quality
```bash
npm run lint
```

### Hot Module Replacement (HMR)
The development server supports HMR - changes are reflected instantly without page reload.

---

## 📄 License

This project is private and for educational/institutional use.

---

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review the component files in `src/` folder
3. Check browser console for error messages

---

**Last Updated**: May 2026
**Version**: 1.0.0
