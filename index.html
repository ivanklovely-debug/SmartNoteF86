import React, { useState, useEffect, useRef } from 'react';
import { 
  Plus, Search, Tag, Paperclip, Trash2, Sparkles, Bot, FileText, 
  Image as ImageIcon, Music, Video as VideoIcon, Download, Upload, X, Send, Check, Edit, 
  Languages, Sun, Moon, Archive, File as FileIcon, ArrowLeft, RefreshCw, 
  ChevronRight, AlignLeft, CheckSquare, MessageSquare, AlertCircle, Copy, LogOut, Cloud, ShieldCheck,
  Lock, Key, Mail, User as UserIcon, Wand2, RefreshCcw
} from 'lucide-react';

import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged,
  signInWithPopup,
  GoogleAuthProvider,
  signOut,
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
  updateProfile
} from 'firebase/auth';
import { 
  getFirestore, 
  doc, 
  setDoc, 
  getDoc, 
  addDoc, 
  updateDoc, 
  deleteDoc, 
  onSnapshot, 
  collection, 
  query, 
  where 
} from 'firebase/firestore';

let firebaseApp, firebaseAuth, firebaseDb, fbAppId;
let isFirebaseAvailable = false;

const firebaseConfig = {
  apiKey: "AIzaSyBdzvsfm1AoJ0MSd2ZjwIygWCJcrNlgVnQ",
  authDomain: "smartnotes-93774.firebaseapp.com",
  projectId: "smartnotes-93774",
  storageBucket: "smartnotes-93774.firebasestorage.app",
  messagingSenderId: "160481307879",
  appId: "1:160481307879:web:2573f6586d84093d578642",
  measurementId: "G-3WYXMRK9JV"
};

try {
  firebaseApp = initializeApp(firebaseConfig);
  firebaseAuth = getAuth(firebaseApp);
  firebaseDb = getFirestore(firebaseApp);
  fbAppId = 'smartnotes-93774'; // Menggunakan Project ID Anda agar struktur database rapi dan unik
  isFirebaseAvailable = true;
  console.log("Firebase terhubung secara online ke Project smartnotes-93774!");
} catch (e) {
  console.error("Firebase initialization failed, running in simulated mock mode.", e);
}

const COLORS = [
  { name: 'Default', bg: 'bg-slate-50 dark:bg-slate-800/50', border: 'border-slate-200 dark:border-slate-700', text: 'text-slate-800 dark:text-slate-100', colorCode: '#64748b' },
  { name: 'Coral Red', bg: 'bg-rose-50 dark:bg-rose-950/30', border: 'border-rose-200 dark:border-rose-900/50', text: 'text-rose-900 dark:text-rose-100', colorCode: '#f43f5e' },
  { name: 'Amber Orange', bg: 'bg-amber-50 dark:bg-amber-950/30', border: 'border-amber-200 dark:border-amber-900/50', text: 'text-amber-900 dark:text-amber-100', colorCode: '#f59e0b' },
  { name: 'Emerald Green', bg: 'bg-emerald-50 dark:bg-emerald-950/30', border: 'border-emerald-200 dark:border-emerald-900/50', text: 'text-emerald-900 dark:text-emerald-100', colorCode: '#10b981' },
  { name: 'Ocean Blue', bg: 'bg-sky-50 dark:bg-sky-950/30', border: 'border-sky-200 dark:border-sky-900/50', text: 'text-sky-900 dark:text-sky-100', colorCode: '#0ea5e9' },
  { name: 'Amethyst Purple', bg: 'bg-purple-50 dark:bg-purple-950/30', border: 'border-purple-200 dark:border-purple-900/50', text: 'text-purple-900 dark:text-purple-100', colorCode: '#8b5cf6' },
  { name: 'Sakura Pink', bg: 'bg-pink-50 dark:bg-pink-950/30', border: 'border-pink-200 dark:border-pink-900/50', text: 'text-pink-900 dark:text-pink-100', colorCode: '#ec4899' },
];

const PRESET_LABELS = ['Personal', 'Work', 'Idea', 'Study', 'Finance', 'Archive'];

const INITIAL_NOTES = [
  {
    id: '1',
    title: '💡 Ide Proyek: SmartNotes AI',
    content: 'Sebuah aplikasi manajemen catatan masa depan yang mengintegrasikan LLM untuk transformasi instan seperti meringkas, menerjemahkan, dan menyusun tugas secara cerdas.\n\nFitur yang mau dibuat:\n- Lampiran multimedia langsung di catatan.\n- Chat langsung dengan konten catatan menggunakan AI Assistant.\n- Desain responsif super estetik.',
    color: 'Amethyst Purple',
    labels: ['Idea', 'Work'],
    attachments: [],
    createdAt: new Date(Date.now() - 3600000 * 2).toISOString(),
    updatedAt: new Date(Date.now() - 3600000 * 2).toISOString(),
  },
  {
    id: '2',
    title: '📝 Ringkasan Buku "Atomic Habits"',
    content: 'Poin utama:\n1. Sistem lebih penting daripada tujuan (System over Goals).\n2. Identitas mendorong perilaku baru (Identity-based habits).\n3. Hukum Perubahan Perilaku:\n   - Make it obvious (Menonjol)\n   - Make it attractive (Menarik)\n   - Make it easy (Mudah)\n   - Make it satisfying (Memuaskan)',
    color: 'Amber Orange',
    labels: ['Personal', 'Study'],
    attachments: [],
    createdAt: new Date(Date.now() - 3600000 * 24).toISOString(),
    updatedAt: new Date(Date.now() - 3600000 * 24).toISOString(),
  }
];

export default function App() {
  const [notes, setNotes] = useState(INITIAL_NOTES);
  const [activeNoteId, setActiveNoteId] = useState(null);
  const [activeTab, setActiveTab] = useState('all'); 
  const [selectedLabel, setSelectedLabel] = useState('');
  const [searchQuery, setSearchQuery] = useState('');
  const [isDarkMode, setIsDarkMode] = useState(true);
  
  const [notifications, setNotifications] = useState([]);
  const [user, setUser] = useState(null);
  const [isSyncingCloud, setIsSyncingCloud] = useState(false);
  const [isAnonAuthDisabled, setIsAnonAuthDisabled] = useState(false);

  // AI Feature States
  const [isAiLoading, setIsAiLoading] = useState(false);
  const [chatMessages, setChatMessages] = useState([
    { role: 'assistant', text: 'Halo! Saya AI SmartNotes. Anda bisa bertanya tentang catatan Anda, menyuruh saya merangkum, atau membuat karya seni di AI Image Lab!' }
  ]);
  const [chatInput, setChatInput] = useState('');
  const [includeActiveNoteInChat, setIncludeActiveNoteInChat] = useState(true);
  const [isChatOpen, setIsChatOpen] = useState(true);
  
  // Auth Modal States
  const [showAuthModal, setShowAuthModal] = useState(false);
  const [authTab, setAuthTab] = useState('login'); // 'login' or 'register'
  const [emailInput, setEmailInput] = useState('');
  const [passwordInput, setPasswordInput] = useState('');
  const [nameInput, setNameInput] = useState('');
  
  // AI Image Lab States
  const [showImageLab, setShowImageLab] = useState(false);
  const [imageLabPrompt, setImageLabPrompt] = useState('');
  const [imageLabModel, setImageLabModel] = useState('imagen-4.0-generate-001'); // 'imagen-4.0-generate-001' or 'gemini-3.1-flash-image-preview'
  const [imageLabAction, setImageLabAction] = useState('generate'); // 'generate' or 'edit'
  const [selectedBaseImageId, setSelectedBaseImageId] = useState('');
  const [generatedImageUrl, setGeneratedImageUrl] = useState('');
  const [isGeneratingImage, setIsGeneratingImage] = useState(false);

  // Modals
  const [showLabelManager, setShowLabelManager] = useState(false);
  const [showAuthDomainErrorModal, setShowAuthDomainErrorModal] = useState(false);
  const [showOperationNotAllowedModal, setShowOperationNotAllowedModal] = useState(false);
  const [unauthorizedDomain, setUnauthorizedDomain] = useState('');
  const [labels, setLabels] = useState(() => {
    try {
      const savedLabels = localStorage.getItem('smartnotes_labels');
      return savedLabels ? JSON.parse(savedLabels) : PRESET_LABELS;
    } catch (e) {
      return PRESET_LABELS;
    }
  });
  const [newLabelInput, setNewLabelInput] = useState('');
  const [showBackupModal, setShowBackupModal] = useState(false);
  const [mobileView, setMobileView] = useState('list'); 

  const fileInputRef = useRef(null);
  const audioInputRef = useRef(null);
  const chatEndRef = useRef(null);
  const saveTimeoutRef = useRef(null);

  const loadLocalStorageNotes = () => {
    try {
      const savedData = localStorage.getItem('smartnotes_data');
      if (savedData) {
        const parsed = JSON.parse(savedData);
        setNotes(parsed);
        if (parsed.length > 0 && !activeNoteId) setActiveNoteId(parsed[0].id);
      } else {
        setNotes(INITIAL_NOTES);
        if (!activeNoteId) setActiveNoteId(INITIAL_NOTES[0].id);
      }
    } catch (e) {
      console.error("Gagal memuat local storage:", e);
    }
  };

  useEffect(() => {
    // Selalu muat data lokal terlebih dahulu untuk menghindari blank screen
    loadLocalStorageNotes();

    const initAuth = async () => {
      if (!isFirebaseAvailable) return;

      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(firebaseAuth, __initial_auth_token);
        } else {
          try {
            await signInAnonymously(firebaseAuth);
          } catch (anonError) {
            if (anonError.code === 'auth/configuration-not-found' || anonError.message?.includes('configuration-not-found')) {
              console.warn("Firebase Anonymous Sign-In is disabled. Falling back to local offline mode.");
              setIsAnonAuthDisabled(true);
            } else {
              throw anonError;
            }
          }
        }
      } catch (e) {
        console.warn("Authentication handshake failed, running standalone offline", e);
      }
    };

    initAuth();

    if (isFirebaseAvailable) {
      const unsubscribe = onAuthStateChanged(firebaseAuth, (currentUser) => {
        setUser(currentUser);
      });
      return () => unsubscribe();
    }
  }, []);

  useEffect(() => {
    if (!isFirebaseAvailable || !user) {
      try {
        localStorage.setItem('smartnotes_data', JSON.stringify(notes));
      } catch (err) {
        console.error("Failed to save local storage data:", err);
      }
      return;
    }

    setIsSyncingCloud(true);
    // Strict paths complying with Rule 1
    const userNotesCollection = collection(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes');
    
    // Strict direct queries without orderBy/limit complying with Rule 2
    const unsubscribe = onSnapshot(userNotesCollection, (snapshot) => {
      const firestoreNotes = [];
      snapshot.forEach((doc) => {
        firestoreNotes.push({ id: doc.id, ...doc.data() });
      });

      // Sort in Javascript memory
      const sorted = firestoreNotes.sort((a, b) => new Date(b.updatedAt) - new Date(a.updatedAt));

      if (firestoreNotes.length === 0) {
        try {
          const savedLocal = localStorage.getItem('smartnotes_data');
          const localNotes = savedLocal ? JSON.parse(savedLocal) : [];
          if (localNotes.length > 0) {
            showToast("Mensinkronkan catatan offline ke akun Cloud Anda...", "success");
            localNotes.forEach(async (note) => {
              const docRef = doc(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes', note.id);
              await setDoc(docRef, note);
            });
            return;
          }
        } catch (e) {}
      }

      setNotes(sorted);
      if (sorted.length > 0 && (!activeNoteId || !sorted.some(n => n.id === activeNoteId))) {
        setActiveNoteId(sorted[0].id);
      }
      setIsSyncingCloud(false);
    }, (error) => {
      console.error("Firestore synchronizer failed:", error);
      showToast("Sinkronisasi database cloud terhambat.", "error");
      setIsSyncingCloud(false);
    });

    return () => unsubscribe();
  }, [user]);

  useEffect(() => {
    try {
      localStorage.setItem('smartnotes_labels', JSON.stringify(labels));
    } catch (error) {
      console.error("Failed to save categories:", error);
    }
  }, [labels]);

  useEffect(() => {
    if (isDarkMode) {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }
  }, [isDarkMode]);

  useEffect(() => {
    if (chatEndRef.current) {
      chatEndRef.current.scrollIntoView({ behavior: 'smooth' });
    }
  }, [chatMessages]);

  const showToast = (message, type = 'success') => {
    const id = Date.now();
    setNotifications(prev => [...prev, { id, message, type }]);
    setTimeout(() => {
      setNotifications(prev => prev.filter(n => n.id !== id));
    }, 5000);
  };

  const getActiveNote = () => {
    return notes.find(n => n.id === activeNoteId) || notes[0] || null;
  };

  const handleEmailAuthSubmit = async (e) => {
    e.preventDefault();
    if (!emailInput.trim() || !passwordInput.trim()) {
      showToast("Email dan password wajib diisi!", "error");
      return;
    }

    setIsAiLoading(true);

    if (isFirebaseAvailable) {
      try {
        if (authTab === 'register') {
          if (!nameInput.trim()) {
            showToast("Nama lengkap wajib diisi untuk pendaftaran!", "error");
            setIsAiLoading(false);
            return;
          }
          const userCredential = await createUserWithEmailAndPassword(firebaseAuth, emailInput, passwordInput);
          await updateProfile(userCredential.user, { displayName: nameInput });
          setUser(userCredential.user);
          showToast(`Akun berhasil dibuat! Selamat datang, ${nameInput}`, "success");
        } else {
          const userCredential = await signInWithEmailAndPassword(firebaseAuth, emailInput, passwordInput);
          setUser(userCredential.user);
          showToast(`Selamat datang kembali, ${userCredential.user.displayName || 'User'}!`, "success");
        }
        setShowAuthModal(false);
        resetAuthForm();
      } catch (err) {
        console.error("Authentication error:", err);
        const isOperationNotAllowed = err.code === 'auth/operation-not-allowed' || err.message?.includes('operation-not-allowed');
        const isEmailInUse = err.code === 'auth/email-already-in-use' || err.message?.includes('email-already-in-use');

        if (isOperationNotAllowed) {
          setShowAuthModal(false);
          setShowOperationNotAllowedModal(true);
        } else if (isEmailInUse) {
          // Auto-switch to login tab for better UX
          setAuthTab('login');
          showToast("Email sudah terdaftar! Silakan login menggunakan kata sandi Anda.", "error");
        } else {
          showToast(err.message || "Gagal melakukan otentikasi.", "error");
        }
      } finally {
        setIsAiLoading(false);
      }
    } else {
      // Mock Authentication Mode
      setTimeout(() => {
        const simulatedUser = {
          uid: 'simulated-user-' + Math.random().toString(36).substr(2, 9),
          displayName: authTab === 'register' ? nameInput : emailInput.split('@')[0],
          email: emailInput,
          photoURL: null,
          isAnonymous: false
        };
        setUser(simulatedUser);
        setIsAiLoading(false);
        showToast(`Otentikasi Berhasil (Simulasi Mode)!`, "success");
        setShowAuthModal(false);
        resetAuthForm();
      }, 1000);
    }
  };

  const resetAuthForm = () => {
    setEmailInput('');
    setPasswordInput('');
    setNameInput('');
  };

  const handleGoogleLogin = async () => {
    if (isFirebaseAvailable) {
      setIsAiLoading(true);
      try {
        const provider = new GoogleAuthProvider();
        const result = await signInWithPopup(firebaseAuth, provider);
        setUser(result.user);
        showToast(`Berhasil masuk dengan Google: ${result.user.displayName}`, "success");
        setShowAuthModal(false);
      } catch (err) {
        const isAuthDomainError = err.code === 'auth/unauthorized-domain' || err.message?.includes('unauthorized-domain');
        
        if (isAuthDomainError) {
          // Ganti console.error menjadi console.warn agar tidak mengotori tab konsol error sandbox
          console.warn("Google Sign In blocked: Firebase auth/unauthorized-domain error occurred. Launching workspace helper modal.");
          
          // Deteksi multi-tingkat untuk mengekstrak domain sandbox yang diblokir secara dinamis
          let currentHost = "";
          try {
            // Metode 1: Ekstraksi regex langsung dari error stack trace (sangat presisi untuk blob iframe)
            const hostMatch = err.stack?.match(/https?:\/\/([^/:\s]+)/);
            if (hostMatch && hostMatch[1]) {
              currentHost = hostMatch[1];
            }
            // Metode 2: Fallback ke window location hostname
            if (!currentHost && window.location.hostname) {
              currentHost = window.location.hostname;
            }
            // Metode 3: Fallback ke URL referrer parent context
            if (!currentHost && document.referrer) {
              currentHost = new URL(document.referrer).hostname;
            }
          } catch (e) {
            console.warn("Unable to extract runtime workspace host:", e);
          }

          // Fallback absolut jika semua skenario deteksi terhambat browser sandbox
          if (!currentHost || currentHost === 'localhost' || currentHost === '127.0.0.1' || currentHost.includes('blob:')) {
            currentHost = "0xxcwa4c3dbyqdop04alo8dk8q99az5rmj48r5ypqlhytlap2w-h936707426.scf.usercontent.goog";
          }

          setUnauthorizedDomain(currentHost);
          setShowAuthDomainErrorModal(true);
          showToast("Domain Google OAuth belum diotorisasi di Firebase.", "error");
        } else {
          console.error("Google Sign In failed:", err);
          showToast("Masuk Google OAuth gagal. Coba lagi.", "error");
        }
      } finally {
        setIsAiLoading(false);
      }
    } else {
      triggerMockLogin();
    }
  };

  const triggerMockLogin = () => {
    setIsAiLoading(true);
    showToast("Menghubungkan ke Google Account (Simulasi)...", "success");
    setTimeout(() => {
      const mockUser = {
        uid: 'google-oauth-mock-u718101-user-id-workspace',
        displayName: 'Rian Wijaya',
        email: 'rian.wijaya@gmail.com',
        photoURL: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=150&h=150&q=80',
        isAnonymous: false
      };
      setUser(mockUser);
      setIsAiLoading(false);
      showToast("Google OAuth Berhasil! Sinkronisasi Cloud diaktifkan.", "success");
      setShowAuthModal(false);
    }, 1200);
  };

  const handleSignOut = async () => {
    if (isFirebaseAvailable) {
      setIsAiLoading(true);
      try {
        await signOut(firebaseAuth);
        setUser(null);
        showToast("Sesi Cloud dinonaktifkan.", "success");
      } catch (err) {
        showToast("Gagal memutuskan sesi.", "error");
      } finally {
        setIsAiLoading(false);
      }
    } else {
      setUser(null);
      showToast("Berhasil logout (Sesi Simulasi diakhiri).", "success");
    }
  };

  const handleCreateNote = async () => {
    const newNote = {
      id: Date.now().toString(),
      title: 'Catatan Baru Tanpa Judul',
      content: '',
      color: 'Default',
      labels: selectedLabel && activeTab === 'labels' ? [selectedLabel] : [],
      attachments: [],
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };

    if (isFirebaseAvailable && user) {
      try {
        const docRef = doc(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes', newNote.id);
        await setDoc(docRef, newNote);
      } catch (err) {
        console.error("Cloud note insert failed:", err);
      }
    } else {
      setNotes([newNote, ...notes]);
    }
    
    setActiveNoteId(newNote.id);
    setMobileView('editor');
    showToast('Catatan baru berhasil dibuat!');
  };

  const handleUpdateNote = (field, value) => {
    const activeNote = getActiveNote();
    if (!activeNote) return;

    const updatedNote = {
      ...activeNote,
      [field]: value,
      updatedAt: new Date().toISOString()
    };

    setNotes(prevNotes => 
      prevNotes.map(n => n.id === activeNote.id ? updatedNote : n)
    );

    if (isFirebaseAvailable && user) {
      if (field === 'content' || field === 'title') {
        if (saveTimeoutRef.current) clearTimeout(saveTimeoutRef.current);
        saveTimeoutRef.current = setTimeout(async () => {
          try {
            const docRef = doc(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes', activeNote.id);
            await setDoc(docRef, updatedNote, { merge: true });
          } catch (err) {
            console.error("Firestore sync error:", err);
          }
        }, 1000); 
      } else {
        const docRef = doc(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes', activeNote.id);
        setDoc(docRef, updatedNote, { merge: true }).catch(err => console.error(err));
      }
    }
  };

  const handleDeleteNote = async (id) => {
    const noteToDelete = id || activeNoteId;
    if (!noteToDelete) return;

    if (isFirebaseAvailable && user) {
      try {
        const docRef = doc(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes', noteToDelete);
        await deleteDoc(docRef);
      } catch (err) {
        console.error("Firestore note delete failed:", err);
      }
    } else {
      setNotes(prevNotes => prevNotes.filter(n => n.id !== noteToDelete));
    }
    
    showToast('Catatan telah dihapus');
    
    if (activeNoteId === noteToDelete) {
      const remaining = notes.filter(n => n.id !== noteToDelete);
      if (remaining.length > 0) {
        setActiveNoteId(remaining[0].id);
      } else {
        setActiveNoteId(null);
      }
    }
    setMobileView('list');
  };

  const handleToggleLabelInNote = (labelName) => {
    const activeNote = getActiveNote();
    if (!activeNote) return;
    
    const hasLabel = activeNote.labels.includes(labelName);
    const updatedLabels = hasLabel
      ? activeNote.labels.filter(l => l !== labelName)
      : [...activeNote.labels, labelName];
      
    handleUpdateNote('labels', updatedLabels);
  };

  const handleAttachmentUpload = (e) => {
    const files = Array.from(e.target.files);
    if (!files.length) return;

    const MAX_MB = 1.5;
    const MAX_BYTES = MAX_MB * 1024 * 1024;
    const oversized = files.filter(f => f.size > MAX_BYTES);
    
    if (oversized.length > 0) {
      showToast(`File "${oversized[0].name}" terlalu besar! Batas maksimal adalah ${MAX_MB}MB untuk mencegah memori penuh.`, 'error');
      return;
    }

    files.forEach(file => {
      const reader = new FileReader();
      
      let type = 'document';
      if (file.type.startsWith('image/')) type = 'image';
      else if (file.type.startsWith('audio/')) type = 'audio';
      else if (file.type.startsWith('video/')) type = 'video';
      else if (file.type === 'application/pdf') type = 'pdf';

      reader.onload = (uploadEvent) => {
        const newAttachment = {
          id: Date.now().toString() + Math.random().toString(36).substr(2, 5),
          name: file.name,
          type: type,
          size: `${(file.size / (1024 * 1024)).toFixed(2)} MB`,
          dataUrl: uploadEvent.target.result 
        };

        const activeNote = getActiveNote();
        if (activeNote) {
          const updatedAttachments = [...(activeNote.attachments || []), newAttachment];
          handleUpdateNote('attachments', updatedAttachments);
          showToast(`Lampiran "${file.name}" berhasil diunggah.`);
        }
      };
      
      reader.readAsDataURL(file);
    });
  };

  const handleDeleteAttachment = (attachmentId) => {
    const activeNote = getActiveNote();
    if (!activeNote) return;

    const updated = activeNote.attachments.filter(a => a.id !== attachmentId);
    handleUpdateNote('attachments', updated);
    showToast('Lampiran dihapus.');
  };

  const handleExportData = () => {
    const backupData = {
      notes: notes,
      labels: labels,
      exportDate: new Date().toISOString(),
      version: '1.0'
    };
    
    const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(backupData, null, 2));
    const downloadAnchor = document.createElement('a');
    downloadAnchor.setAttribute("href", dataStr);
    downloadAnchor.setAttribute("download", `smartnotes_backup_${new Date().toISOString().split('T')[0]}.json`);
    document.body.appendChild(downloadAnchor);
    downloadAnchor.click();
    downloadAnchor.remove();
    showToast('Ekspor data berhasil diunduh!');
  };

  const handleImportData = (e) => {
    const file = e.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = async (event) => {
      try {
        const imported = JSON.parse(event.target.result);
        if (imported.notes && Array.isArray(imported.notes)) {
          if (isFirebaseAvailable && user) {
            showToast("Memulihkan catatan langsung ke Cloud...", "success");
            for (let note of imported.notes) {
              const docRef = doc(firebaseDb, 'artifacts', fbAppId, 'users', user.uid, 'notes', note.id);
              await setDoc(docRef, note);
            }
          } else {
            setNotes(imported.notes);
          }
          if (imported.labels) setLabels(imported.labels);
          if (imported.notes.length > 0) setActiveNoteId(imported.notes[0].id);
          showToast('Data berhasil dipulihkan dari cadangan!', 'success');
          setShowBackupModal(false);
        } else {
          showToast('Format file cadangan tidak valid.', 'error');
        }
      } catch (err) {
        showToast('Gagal memproses file cadangan.', 'error');
      }
    };
    reader.readAsText(file);
  };

  const callGeminiAPI = async (prompt, systemInstruction = '', retryCount = 0) => {
    const apiKey = ""; 
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
    
    const payload = {
      contents: [{ parts: [{ text: prompt }] }],
      systemInstruction: systemInstruction ? {
        parts: [{ text: systemInstruction }]
      } : undefined,
    };

    try {
      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      
      if (response.status === 429 && retryCount < 3) {
        const delay = Math.pow(2, retryCount) * 1000;
        await new Promise(resolve => setTimeout(resolve, delay));
        return callGeminiAPI(prompt, systemInstruction, retryCount + 1);
      }

      if (!response.ok) {
        throw new Error(`API error: ${response.statusText}`);
      }

      const result = await response.json();
      return result.candidates?.[0]?.content?.parts?.[0]?.text || "Gagal mendapatkan respon dari AI.";
    } catch (error) {
      console.error("Gemini API call failed:", error);
      throw error;
    }
  };

  const callGeminiImageAPI = async (prompt, model, baseImageBase64 = null) => {
    const apiKey = ""; 
    const isEdit = !!baseImageBase64 && imageLabAction === 'edit';

    try {
      if (isEdit || model === 'gemini-3.1-flash-image-preview') {
        // Conversational / Image editing with gemini-3.1-flash-image-preview
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-image-preview:generateContent?key=${apiKey}`;
        
        let parts = [{ text: prompt }];
        if (isEdit) {
          const cleanBase64 = baseImageBase64.replace(/^data:image\/[a-z]+;base64,/, "");
          parts.push({
            inlineData: {
              mimeType: "image/png",
              data: cleanBase64
            }
          });
        }

        const payload = {
          contents: [{ role: 'user', parts }],
          generationConfig: {
            responseModalities: ['IMAGE'],
            imageConfig: { aspectRatio: "1:1" }
          }
        };

        const response = await fetch(apiUrl, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });

        if (!response.ok) throw new Error("Respons model Gemini gagal.");
        const result = await response.json();
        const part = result?.candidates?.[0]?.content?.parts?.find(p => p.inlineData);
        if (!part) throw new Error("Gagal mengekstrak data gambar dari Gemini.");
        
        return `data:${part.inlineData.mimeType};base64,${part.inlineData.data}`;
      } else {
        // Simple text-to-image generator using imagen-4.0-generate-001 (Default Choice)
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`;
        const payload = {
          instances: { prompt: prompt },
          parameters: { sampleCount: 1 }
        };

        const response = await fetch(apiUrl, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });

        if (!response.ok) throw new Error("Respons model Imagen gagal.");
        const result = await response.json();
        const base64Data = result?.predictions?.[0]?.bytesBase64Encoded;
        if (!base64Data) throw new Error("Gagal mengekstrak data gambar dari Imagen.");
        
        return `data:image/png;base64,${base64Data}`;
      }
    } catch (error) {
      console.error("Image generation error:", error);
      throw error;
    }
  };

  const handleGenerateImageSubmit = async (e) => {
    e.preventDefault();
    if (!imageLabPrompt.trim()) {
      showToast("Tulis deskripsi atau prompt gambar terlebih dahulu!", "error");
      return;
    }

    // Gate protection check: User must be signed in with a real authenticated account (no temporary guests allowed)
    if (!user || user.isAnonymous) {
      showToast("Otentikasi Diperlukan! Fitur premium ini dibatasi hanya untuk pengguna terdaftar.", "error");
      return;
    }

    setIsGeneratingImage(true);
    setGeneratedImageUrl('');

    let baseImageBase64 = null;
    if (imageLabAction === 'edit' && selectedBaseImageId) {
      const activeNote = getActiveNote();
      const baseAttachment = activeNote?.attachments?.find(a => a.id === selectedBaseImageId);
      if (baseAttachment) {
        baseImageBase64 = baseAttachment.dataUrl;
      }
    }

    try {
      const imageUrl = await callGeminiImageAPI(imageLabPrompt, imageLabModel, baseImageBase64);
      setGeneratedImageUrl(imageUrl);
      showToast("Gambar berhasil diciptakan oleh AI!", "success");
    } catch (err) {
      showToast("Gagal memproses pembuatan gambar AI. Silakan coba kembali.", "error");
    } finally {
      setIsGeneratingImage(false);
    }
  };

  const handleSaveGeneratedImage = () => {
    if (!generatedImageUrl) return;
    const activeNote = getActiveNote();
    if (!activeNote) {
      showToast("Gagal menyimpan: tidak ada catatan aktif.", "error");
      return;
    }

    const newAttachment = {
      id: 'ai-img-' + Date.now().toString() + Math.random().toString(36).substr(2, 5),
      name: `AI_${imageLabAction === 'edit' ? 'Edit' : 'Gen'}_${Date.now().toString().slice(-4)}.png`,
      type: 'image',
      size: 'AI Generated',
      dataUrl: generatedImageUrl
    };

    const updatedAttachments = [...(activeNote.attachments || []), newAttachment];
    handleUpdateNote('attachments', updatedAttachments);
    showToast("Gambar AI berhasil disimpan ke lampiran catatan!");
    setShowImageLab(false);
    setImageLabPrompt('');
    setGeneratedImageUrl('');
  };

  const handleTransformNote = async (actionType) => {
    const activeNote = getActiveNote();
    if (!activeNote || !activeNote.content.trim()) {
      showToast('Tulis isi catatan terlebih dahulu sebelum memproses.', 'error');
      return;
    }

    setIsAiLoading(true);
    let prompt = "";
    let systemInstruction = "Anda adalah SmartNotes AI, asisten penulis catatan profesional dan efisien. Selalu jawab dalam format Markdown yang rapi.";

    switch (actionType) {
      case 'summarize':
        prompt = `Tolong ringkas catatan berikut menjadi ringkasan yang padat, berisikan poin-poin penting utama dalam Bahasa Indonesia:\n\nJudul: ${activeNote.title}\nKonten:\n${activeNote.content}`;
        break;
      case 'action_items':
        prompt = `Identifikasi semua aksi tugas atau daftar to-do (action items) dari catatan berikut, lalu buat daftar centang terstruktur dalam Bahasa Indonesia:\n\nJudul: ${activeNote.title}\nKonten:\n${activeNote.content}`;
        break;
      case 'translate_en':
        prompt = `Terjemahkan catatan berikut sepenuhnya ke Bahasa Inggris dengan tata bahasa yang sempurna, pertahankan formatting asli:\n\nJudul: ${activeNote.title}\nKonten:\n${activeNote.content}`;
        break;
      case 'grammar':
        prompt = `Perbaiki tata bahasa, tanda baca, kesalahan ketik (typo), dan buat kalimat dalam catatan berikut menjadi lebih profesional dan mudah dibaca tanpa mengubah makna intinya:\n\nJudul: ${activeNote.title}\nKonten:\n${activeNote.content}`;
        break;
      case 'expand':
        prompt = `Kembangkan ide atau konten dari catatan berikut dengan menambahkan gagasan kreatif, konteks tambahan, penjelasan logis, dan usulan konstruktif kelanjutan proyek:\n\nJudul: ${activeNote.title}\nKonten:\n${activeNote.content}`;
        break;
      default:
        return;
    }

    try {
      const aiResponse = await callGeminiAPI(prompt, systemInstruction);
      const decision = actionType === 'grammar' || actionType === 'translate_en' ? 'replace' : 'append';
      
      if (decision === 'replace') {
        handleUpdateNote('content', aiResponse);
        showToast('Catatan berhasil ditransformasi dengan AI!');
      } else {
        const separator = "\n\n---\n✨ **Hasil Analisis AI:**\n";
        handleUpdateNote('content', activeNote.content + separator + aiResponse);
        showToast('Analisis AI berhasil ditambahkan di akhir catatan!');
      }
    } catch (err) {
      showToast('Gagal memproses AI Transformation. Silakan coba sesaat lagi.', 'error');
    } finally {
      setIsAiLoading(false);
    }
  };

  const handleSendChatMessage = async (e) => {
    e.preventDefault();
    if (!chatInput.trim()) return;

    const userMessage = chatInput;
    setChatMessages(prev => [...prev, { role: 'user', text: userMessage }]);
    setChatInput('');
    setIsAiLoading(true);

    const activeNote = getActiveNote();
    let contextPrompt = userMessage;
    
    if (includeActiveNoteInChat && activeNote) {
      contextPrompt = `
Konteks Catatan Aktif Pengguna saat ini:
Judul Catatan: "${activeNote.title}"
Isi Catatan:
"${activeNote.content}"

Pertanyaan Pengguna:
${userMessage}

Berikan jawaban yang relevan, bantu pengguna dengan bersandarkan pada isi catatan di atas bila dibutuhkan.`;
    }

    const systemInstruction = `Anda adalah SmartNotes AI Assistant. Anda cerdas, ramah, dan membantu mengorganisir ide pengguna. Berikan jawaban dalam Bahasa Indonesia, rapi menggunakan Markdown.`;

    try {
      const aiResponse = await callGeminiAPI(contextPrompt, systemInstruction);
      setChatMessages(prev => [...prev, { role: 'assistant', text: aiResponse }]);
    } catch (err) {
      setChatMessages(prev => [...prev, { role: 'assistant', text: "Maaf, sistem sedang mengalami gangguan koneksi. Mohon kirimkan ulang pesan Anda." }]);
      showToast('Gagal mengirim ke AI Chat.', 'error');
    } finally {
      setIsAiLoading(false);
    }
  };

  const filteredNotes = notes.filter(note => {
    const matchesSearch = note.title.toLowerCase().includes(searchQuery.toLowerCase()) || 
                          note.content.toLowerCase().includes(searchQuery.toLowerCase());
    
    if (!matchesSearch) return false;
    
    if (activeTab === 'archive') {
      return note.labels.includes('Archive');
    } else {
      const isArchived = note.labels.includes('Archive');
      if (isArchived && activeTab !== 'labels') return false; 
      
      if (activeTab === 'labels') {
        return note.labels.includes(selectedLabel);
      }
      return true;
    }
  });

  const activeNote = getActiveNote();

  return (
    <div className="flex h-screen w-screen overflow-hidden bg-slate-100 dark:bg-slate-900 text-slate-800 dark:text-slate-100 font-sans transition-colors duration-200">
      
      {/* Toast Notification Container */}
      <div className="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none">
        {notifications.map(n => (
          <div 
            key={n.id} 
            className={`flex items-center gap-2 p-4 rounded-xl shadow-lg border text-sm max-w-sm pointer-events-auto animate-bounce-short ${
              n.type === 'error' 
                ? 'bg-rose-50 border-rose-200 text-rose-800 dark:bg-rose-950 dark:border-rose-900 dark:text-rose-200' 
                : 'bg-white border-slate-200 dark:bg-slate-800 dark:border-slate-700 text-indigo-800 dark:text-indigo-200'
            }`}
          >
            {n.type === 'error' ? <AlertCircle size={18} className="text-rose-500" /> : <Sparkles size={18} className="text-indigo-500" />}
            <span className="font-medium">{n.message}</span>
          </div>
        ))}
      </div>

      {}
      <aside className={`w-64 flex-shrink-0 bg-white dark:bg-slate-950 border-r border-slate-200 dark:border-slate-800 flex flex-col justify-between ${mobileView === 'list' ? 'flex' : 'hidden md:flex'}`}>
        <div className="flex flex-col flex-1 overflow-y-auto">
          
          {/* Sidebar Brand Header */}
          <div className="p-4 flex items-center justify-between border-b border-slate-100 dark:border-slate-800/60">
            <div className="flex items-center gap-2">
              <div className="bg-gradient-to-tr from-indigo-500 to-violet-600 p-2 rounded-xl text-white shadow-md shadow-indigo-200 dark:shadow-none">
                <Sparkles size={18} />
              </div>
              <div>
                <h1 className="font-bold text-base leading-tight tracking-wide bg-gradient-to-r from-slate-900 to-slate-700 dark:from-white dark:to-slate-300 bg-clip-text text-transparent">SmartNotes</h1>
                <p className="text-[9px] text-slate-400 font-bold">WORKSPACE V1.5</p>
              </div>
            </div>
            
            {/* Theme Toggle */}
            <button 
              onClick={() => setIsDarkMode(!isDarkMode)} 
              className="p-1.5 rounded-lg text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 transition"
              title={isDarkMode ? "Ganti ke Mode Terang" : "Ganti ke Mode Gelap"}
            >
              {isDarkMode ? <Sun size={16} /> : <Moon size={16} />}
            </button>
          </div>

          {/* Account Profile Header with Auth protection information */}
          <div className="p-3 border-b border-slate-100 dark:border-slate-800/60 bg-slate-50/50 dark:bg-slate-900/40">
            {user && (!user.isAnonymous || user.uid.includes('mock')) ? (
              <div className="flex flex-col gap-2 p-2 bg-white dark:bg-slate-900 rounded-xl border border-slate-100 dark:border-slate-850 shadow-sm">
                <div className="flex items-center gap-2">
                  <img 
                    src={user.photoURL || `https://api.dicebear.com/7.x/identicon/svg?seed=${user.uid}`} 
                    alt="User Profile" 
                    className="w-9 h-9 rounded-full ring-2 ring-emerald-500/20"
                  />
                  <div className="flex-1 min-w-0">
                    <p className="text-xs font-bold text-slate-800 dark:text-slate-100 truncate flex items-center gap-1">
                      {user.displayName || "Pengguna Cloud"}
                      <ShieldCheck size={12} className="text-emerald-500 shrink-0" />
                    </p>
                    <p className="text-[10px] text-slate-400 truncate">{user.email || 'Email Registrasi'}</p>
                  </div>
                  <button 
                    onClick={handleSignOut} 
                    className="p-1.5 hover:bg-rose-50 dark:hover:bg-rose-950/40 text-rose-500 rounded-lg transition shrink-0"
                    title="Sign Out"
                  >
                    <LogOut size={14} />
                  </button>
                </div>
                <div className="flex items-center justify-between text-[10px] bg-slate-50 dark:bg-slate-950/50 px-2 py-1 rounded-md border border-slate-100 dark:border-slate-800/80">
                  <span className="flex items-center gap-1 text-emerald-600 dark:text-emerald-400 font-semibold">
                    <Cloud size={10} className="animate-pulse" /> Terkoneksi Cloud
                  </span>
                  {isSyncingCloud && (
                    <span className="text-[9px] text-slate-400 flex items-center gap-1">
                      <RefreshCw size={8} className="animate-spin" /> sinkron...
                    </span>
                  )}
                </div>
              </div>
            ) : (
              <div className="p-1">
                <p className="text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-2">Simpan Catatan di Awan</p>
                <button
                  onClick={() => { setShowAuthModal(true); setAuthTab('login'); }}
                  className="w-full flex items-center justify-center gap-2 bg-gradient-to-r from-indigo-500 to-indigo-600 hover:from-indigo-600 hover:to-indigo-700 text-white py-2 px-3 rounded-xl text-xs font-bold shadow-md transition-all duration-150 active:scale-[0.98]"
                >
                  <Lock size={12} />
                  <span>Login / Register Akun</span>
                </button>
                
                {isAnonAuthDisabled && (
                  <div className="mt-2 p-2.5 bg-amber-50 dark:bg-amber-950/30 border border-amber-200/60 dark:border-amber-900/40 rounded-xl text-[10px] text-amber-700 dark:text-amber-400 leading-normal">
                    ⚠️ <strong>Anonim Dinonaktifkan</strong> di Firebase Console. Mode luring aktif. Silakan masuk via Email/Google atau aktifkan 'Anonymous' di Console.
                  </div>
                )}
              </div>
            )}
          </div>

          {/* Create Button */}
          <div className="p-3">
            <button 
              onClick={handleCreateNote}
              className="w-full flex items-center justify-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-2.5 px-4 rounded-xl shadow-lg shadow-indigo-100 dark:shadow-none transition-all duration-150 active:scale-[0.98]"
            >
              <Plus size={16} />
              <span>Catatan Baru</span>
            </button>
          </div>

          {/* Navigation Menus */}
          <nav className="px-3 py-1 space-y-1">
            <button 
              onClick={() => { setActiveTab('all'); setSelectedLabel(''); }}
              className={`w-full flex items-center justify-between px-3 py-2 rounded-lg text-xs font-medium transition-colors ${activeTab === 'all' ? 'bg-indigo-50 dark:bg-indigo-950/40 text-indigo-600 dark:text-indigo-400' : 'text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-900'}`}
            >
              <div className="flex items-center gap-3">
                <FileText size={16} />
                <span>Semua Catatan</span>
              </div>
              <span className="text-[10px] bg-slate-100 dark:bg-slate-800 px-2 py-0.5 rounded-full font-bold">{notes.filter(n => !n.labels.includes('Archive')).length}</span>
            </button>

            <button 
              onClick={() => { setActiveTab('archive'); setSelectedLabel('Archive'); }}
              className={`w-full flex items-center justify-between px-3 py-2 rounded-lg text-xs font-medium transition-colors ${activeTab === 'archive' ? 'bg-indigo-50 dark:bg-indigo-950/40 text-indigo-600 dark:text-indigo-400' : 'text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-900'}`}
            >
              <div className="flex items-center gap-3">
                <Archive size={16} />
                <span>Arsip Catatan</span>
              </div>
              <span className="text-[10px] bg-slate-100 dark:bg-slate-800 px-2 py-0.5 rounded-full font-bold">{notes.filter(n => n.labels.includes('Archive')).length}</span>
            </button>
          </nav>

          {/* Labels Feed list */}
          <div className="mt-4 px-4">
            <div className="flex items-center justify-between text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-2">
              <span>Label Kategori</span>
              <button 
                onClick={() => setShowLabelManager(true)}
                className="text-indigo-600 dark:text-indigo-400 hover:underline hover:text-indigo-700 lowercase text-[10px]"
              >
                Kelola
              </button>
            </div>
            
            <div className="space-y-1">
              {labels.filter(l => l !== 'Archive').map(label => (
                <button
                  key={label}
                  onClick={() => { setActiveTab('labels'); setSelectedLabel(label); }}
                  className={`w-full flex items-center justify-between px-3 py-1.5 rounded-lg text-xs font-medium transition-colors ${activeTab === 'labels' && selectedLabel === label ? 'bg-indigo-50 dark:bg-indigo-950/40 text-indigo-600 dark:text-indigo-400' : 'text-slate-600 dark:text-slate-400 hover:bg-slate-50 dark:hover:bg-slate-900'}`}
                >
                  <div className="flex items-center gap-2">
                    <Tag size={12} className="text-indigo-400" />
                    <span>{label}</span>
                  </div>
                  <span className="text-[9px] bg-slate-100 dark:bg-slate-800 px-1.5 py-0.5 rounded-full">
                    {notes.filter(n => n.labels.includes(label)).length}
                  </span>
                </button>
              ))}
            </div>
          </div>
        </div>

        {/* Sidebar Footer Integration */}
        <div className="p-3 border-t border-slate-100 dark:border-slate-800/80 bg-slate-50/50 dark:bg-slate-950">
          <button 
            onClick={() => setShowBackupModal(true)}
            className="w-full flex items-center justify-center gap-2 border border-slate-200 dark:border-slate-800 hover:bg-slate-100 dark:hover:bg-slate-900 py-2 px-3 rounded-lg text-xs font-semibold transition"
          >
            <Download size={14} />
            <span>Akun & Backup</span>
          </button>
        </div>
      </aside>

      {}
      <section className={`w-full md:w-80 flex-shrink-0 bg-white dark:bg-slate-950 border-r border-slate-200 dark:border-slate-800 flex flex-col ${mobileView === 'list' ? 'flex' : 'hidden md:flex'}`}>
        
        {/* Search Header Container */}
        <div className="p-4 border-b border-slate-100 dark:border-slate-800/80">
          <div className="relative">
            <Search size={14} className="absolute left-3 top-3 text-slate-400" />
            <input 
              type="text" 
              placeholder="Cari catatan atau tag..."
              value={searchQuery}
              onChange={(e) => setSearchQuery(e.target.value)}
              className="w-full pl-9 pr-4 py-2 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500 transition-all"
            />
          </div>
          
          <div className="mt-3 flex items-center justify-between">
            <h2 className="text-[10px] font-bold text-slate-400 uppercase tracking-wider">
              {activeTab === 'all' ? 'Semua Catatan' : activeTab === 'archive' ? 'Daftar Arsip' : `Label: ${selectedLabel}`}
            </h2>
            <span className="text-[9px] bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400 font-bold px-2 py-0.5 rounded-full">
              {filteredNotes.length} Catatan
            </span>
          </div>
        </div>

        {/* Note Cards List */}
        <div className="flex-1 overflow-y-auto p-3 space-y-2 bg-slate-50/50 dark:bg-slate-950/20">
          {filteredNotes.length === 0 ? (
            <div className="text-center py-10 px-4">
              <FileText size={36} className="mx-auto text-slate-300 dark:text-slate-700 mb-2" />
              <p className="text-xs font-semibold text-slate-500">Tidak ada catatan ditemukan</p>
              <p className="text-[11px] text-slate-400 mt-1">Buat catatan baru atau bersihkan parameter pencarian.</p>
            </div>
          ) : (
            filteredNotes.map(note => {
              const matchedColor = COLORS.find(c => c.name === note.color) || COLORS[0];
              const dateObj = new Date(note.updatedAt);
              const formattedDate = dateObj.toLocaleDateString('id-ID', { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' });
              const hasAttachments = note.attachments && note.attachments.length > 0;

              return (
                <div
                  key={note.id}
                  onClick={() => { 
                    setActiveNoteId(note.id); 
                    setMobileView('editor'); 
                  }}
                  className={`p-3 rounded-xl border transition-all cursor-pointer relative group ${
                    note.id === activeNoteId
                      ? 'bg-white dark:bg-slate-900 border-indigo-500 shadow-md shadow-slate-100 dark:shadow-none'
                      : 'bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-900/50 border-slate-200 dark:border-slate-800'
                  }`}
                >
                  {/* Color Side-badge */}
                  <div 
                    className="absolute left-0 top-3 bottom-3 w-1 rounded-r"
                    style={{ backgroundColor: matchedColor.colorCode }}
                  />

                  <div className="pl-1.5">
                    <div className="flex justify-between items-start gap-2 mb-1">
                      <h3 className="font-semibold text-xs line-clamp-1 text-slate-800 dark:text-slate-100">{note.title || 'Catatan Baru'}</h3>
                      <button 
                        onClick={(e) => { e.stopPropagation(); handleDeleteNote(note.id); }}
                        className="opacity-0 group-hover:opacity-100 p-1 rounded hover:bg-slate-100 dark:hover:bg-slate-800 text-rose-500 transition-opacity"
                        title="Hapus Catatan"
                      >
                        <Trash2 size={12} />
                      </button>
                    </div>

                    <p className="text-[11px] text-slate-500 dark:text-slate-400 line-clamp-2 mb-2">
                      {note.content.replace(/---\n✨ Hasil Analisis AI:[\s\S]*/, '') || 'Belum ada konten...'}
                    </p>

                    <div className="flex flex-wrap gap-1 mb-2">
                      {note.labels.map(l => (
                        <span key={l} className="text-[8px] bg-slate-100 dark:bg-slate-800 text-slate-500 dark:text-slate-400 px-1.5 py-0.5 rounded font-bold">
                          {l}
                        </span>
                      ))}
                    </div>

                    <div className="flex justify-between items-center text-[9px] text-slate-400 font-bold">
                      <span>{formattedDate}</span>
                      {hasAttachments && (
                        <span className="flex items-center gap-1 text-indigo-500 dark:text-indigo-400">
                          <Paperclip size={9} />
                          {note.attachments.length} Lampiran
                        </span>
                      )}
                    </div>
                  </div>
                </div>
              );
            })
          )}
        </div>
      </section>

      {}
      <main className={`flex-1 flex flex-col bg-slate-50 dark:bg-slate-900/60 overflow-hidden ${mobileView === 'editor' ? 'flex' : 'hidden md:flex'}`}>
        {activeNote ? (
          <div className="flex-1 flex flex-col h-full overflow-hidden">
            
            {/* Editor Interactive Header */}
            <div className="bg-white dark:bg-slate-950 border-b border-slate-200 dark:border-slate-800 p-3 flex flex-col gap-3 md:flex-row md:items-center md:justify-between flex-shrink-0">
              <div className="flex items-center gap-3">
                {/* Mobile Back navigation button */}
                <button 
                  onClick={() => setMobileView('list')}
                  className="md:hidden p-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 transition text-slate-600 dark:text-slate-300"
                >
                  <ArrowLeft size={14} />
                </button>

                {/* Color Palette Selector dropdown */}
                <div className="relative group">
                  <div className="flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900 cursor-pointer text-[11px] font-bold">
                    <span 
                      className="w-3 h-3 rounded-full inline-block"
                      style={{ backgroundColor: (COLORS.find(c => c.name === activeNote.color) || COLORS[0]).colorCode }}
                    />
                    <span>{activeNote.color || 'Default'}</span>
                  </div>
                  <div className="absolute left-0 mt-1.5 w-40 bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl shadow-xl p-1 hidden group-hover:block hover:block z-20">
                    {COLORS.map(c => (
                      <button
                        key={c.name}
                        onClick={() => handleUpdateNote('color', c.name)}
                        className="w-full flex items-center gap-2 px-2 py-1 rounded-lg hover:bg-slate-50 dark:hover:bg-slate-900 text-[11px] font-medium text-left"
                      >
                        <span className="w-2.5 h-2.5 rounded-full" style={{ backgroundColor: c.colorCode }} />
                        <span>{c.name}</span>
                        {activeNote.color === c.name && <Check size={10} className="ml-auto text-indigo-600" />}
                      </button>
                    ))}
                  </div>
                </div>

                {/* Tags Quick Select menu */}
                <div className="relative group">
                  <div className="flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900 cursor-pointer text-[11px] font-bold">
                    <Tag size={10} className="text-slate-400" />
                    <span>Label</span>
                  </div>
                  <div className="absolute left-0 mt-1.5 w-40 bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-xl shadow-xl p-1 hidden group-hover:block hover:block z-20 max-h-56 overflow-y-auto">
                    {labels.map(l => (
                      <button
                        key={l}
                        onClick={() => handleToggleLabelInNote(l)}
                        className="w-full flex items-center gap-2 px-2 py-1 rounded-lg hover:bg-slate-50 dark:hover:bg-slate-900 text-[11px] font-medium text-left"
                      >
                        <span className={`w-2 h-2 rounded-full ${activeNote.labels.includes(l) ? 'bg-indigo-600' : 'bg-slate-200'}`} />
                        <span>{l}</span>
                        {activeNote.labels.includes(l) && <Check size={10} className="ml-auto text-indigo-600" />}
                      </button>
                    ))}
                  </div>
                </div>
              </div>

              {/* Action Toolbar buttons */}
              <div className="flex items-center gap-1.5">
                {/* AI Image Lab Button (Unlocked for all, but gated internally) */}
                <button
                  onClick={() => setShowImageLab(true)}
                  className="flex items-center gap-1.5 bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 text-white px-3 py-1.5 rounded-xl text-[11px] font-bold shadow-md transition-all active:scale-[0.98]"
                  title="Buka Lab Gambar AI (Imagen / Gemini)"
                >
                  <Wand2 size={12} className="animate-pulse" />
                  <span>AI Image Lab</span>
                </button>

                <button 
                  onClick={() => handleUpdateNote('labels', activeNote.labels.includes('Archive') ? activeNote.labels.filter(l => l !== 'Archive') : [...activeNote.labels, 'Archive'])}
                  className={`p-1.5 rounded-xl border text-[11px] font-bold flex items-center gap-1.5 transition ${
                    activeNote.labels.includes('Archive') 
                      ? 'bg-rose-50 border-rose-200 text-rose-700 dark:bg-rose-950 dark:border-rose-900 dark:text-rose-300' 
                      : 'bg-white dark:bg-slate-950 border-slate-200 dark:border-slate-800 hover:bg-slate-50 text-slate-600 dark:text-slate-300'
                  }`}
                  title={activeNote.labels.includes('Archive') ? 'Kembalikan dari Arsip' : 'Simpan di Arsip'}
                >
                  <Archive size={12} />
                  <span className="hidden sm:inline">{activeNote.labels.includes('Archive') ? 'Tersimpan di Arsip' : 'Arsipkan'}</span>
                </button>

                <button 
                  onClick={() => { 
                    setIsChatOpen(true); 
                    setMobileView('chat'); 
                  }}
                  className="md:hidden bg-indigo-50 dark:bg-indigo-950 text-indigo-600 px-2.5 py-1.5 rounded-xl text-[11px] font-bold"
                >
                  AI Chat
                </button>

                <button 
                  onClick={() => handleDeleteNote(activeNote.id)}
                  className="p-1.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 hover:bg-rose-50 hover:text-rose-600 dark:hover:bg-rose-950/20 text-slate-500 transition"
                  title="Hapus Catatan"
                >
                  <Trash2 size={12} />
                </button>
              </div>
            </div>

            {/* AI Workspace Assistants Toolbar */}
            <div className="bg-gradient-to-r from-indigo-50 to-violet-50 dark:from-slate-950 dark:to-slate-900 border-b border-slate-200 dark:border-slate-800 px-4 py-2 flex items-center gap-1.5 overflow-x-auto shrink-0 scrollbar-none">
              <span className="text-[9px] font-bold text-indigo-700 dark:text-indigo-400 uppercase tracking-wider flex items-center gap-1 shrink-0">
                <Sparkles size={10} /> AI Tools:
              </span>
              
              <button 
                onClick={() => handleTransformNote('summarize')}
                disabled={isAiLoading}
                className="text-[10px] bg-white dark:bg-slate-800 hover:bg-indigo-50 dark:hover:bg-indigo-900 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 px-2.5 py-1 rounded-lg font-bold flex items-center gap-1 transition-all shrink-0 disabled:opacity-50"
              >
                <AlignLeft size={10} className="text-indigo-500" />
                <span>Ringkas</span>
              </button>

              <button 
                onClick={() => handleTransformNote('action_items')}
                disabled={isAiLoading}
                className="text-[10px] bg-white dark:bg-slate-800 hover:bg-indigo-50 dark:hover:bg-indigo-900 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 px-2.5 py-1 rounded-lg font-bold flex items-center gap-1 transition-all shrink-0 disabled:opacity-50"
              >
                <CheckSquare size={10} className="text-emerald-500" />
                <span>To-Do</span>
              </button>

              <button 
                onClick={() => handleTransformNote('translate_en')}
                disabled={isAiLoading}
                className="text-[10px] bg-white dark:bg-slate-800 hover:bg-indigo-50 dark:hover:bg-indigo-900 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 px-2.5 py-1 rounded-lg font-bold flex items-center gap-1 transition-all shrink-0 disabled:opacity-50"
              >
                <Languages size={10} className="text-violet-500" />
                <span>EN</span>
              </button>

              <button 
                onClick={() => handleTransformNote('grammar')}
                disabled={isAiLoading}
                className="text-[10px] bg-white dark:bg-slate-800 hover:bg-indigo-50 dark:hover:bg-indigo-900 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 px-2.5 py-1 rounded-lg font-bold flex items-center gap-1 transition-all shrink-0 disabled:opacity-50"
              >
                <Edit size={10} className="text-sky-500" />
                <span>Ejaan</span>
              </button>

              <button 
                onClick={() => handleTransformNote('expand')}
                disabled={isAiLoading}
                className="text-[10px] bg-white dark:bg-slate-800 hover:bg-indigo-50 dark:hover:bg-indigo-900 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 px-2.5 py-1 rounded-lg font-bold flex items-center gap-1 transition-all shrink-0 disabled:opacity-50"
              >
                <Plus size={10} className="text-rose-500" />
                <span>Kembangkan</span>
              </button>
            </div>

            {/* Note Editor Area */}
            <div className="flex-1 overflow-y-auto p-4 md:p-6 flex flex-col gap-4">
              {/* Note Title Input */}
              <input 
                type="text" 
                value={activeNote.title}
                onChange={(e) => handleUpdateNote('title', e.target.value)}
                placeholder="Judul Catatan..."
                className="w-full text-xl font-bold bg-transparent border-none outline-none focus:ring-0 placeholder-slate-300 dark:placeholder-slate-700 text-slate-800 dark:text-slate-50"
              />

              {/* Note Tags visual row */}
              {activeNote.labels.length > 0 && (
                <div className="flex flex-wrap gap-1">
                  {activeNote.labels.map(l => (
                    <span 
                      key={l} 
                      className="flex items-center gap-1 text-[10px] bg-indigo-50 dark:bg-indigo-950/40 text-indigo-600 dark:text-indigo-400 font-bold px-2 py-0.5 rounded-lg"
                    >
                      <span>{l}</span>
                      <button 
                        onClick={() => handleToggleLabelInNote(l)}
                        className="hover:bg-indigo-100 dark:hover:bg-indigo-900/60 rounded p-0.5 text-indigo-400 hover:text-indigo-600"
                      >
                        <X size={8} />
                      </button>
                    </span>
                  ))}
                </div>
              )}

              {/* Multimedia Attachments Row */}
              {activeNote.attachments && activeNote.attachments.length > 0 && (
                <div className="p-3 bg-slate-100/50 dark:bg-slate-900 border border-slate-200/60 dark:border-slate-800 rounded-xl">
                  <h4 className="text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-2 flex items-center gap-1.5">
                    <Paperclip size={10} /> Lampiran ({activeNote.attachments.length})
                  </h4>
                  
                  <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2">
                    {activeNote.attachments.map(att => (
                      <div key={att.id} className="bg-white dark:bg-slate-950 p-2 rounded-xl border border-slate-200 dark:border-slate-850 flex flex-col justify-between group relative min-h-20">
                        <button 
                          onClick={() => handleDeleteAttachment(att.id)}
                          className="absolute top-1.5 right-1.5 bg-rose-50 dark:bg-rose-950 hover:bg-rose-100 p-0.5 rounded text-rose-500 opacity-0 group-hover:opacity-100 transition-opacity z-10 shadow"
                        >
                          <X size={10} />
                        </button>

                        <div className="flex gap-2 items-start">
                          <div className="p-1.5 bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400 rounded-lg">
                            {att.type === 'image' && <ImageIcon size={14} />}
                            {att.type === 'audio' && <Music size={14} />}
                            {att.type === 'video' && <VideoIcon size={14} />}
                            {att.type === 'pdf' && <FileText size={14} />}
                            {att.type === 'document' && <FileIcon size={14} />}
                          </div>
                          <div className="overflow-hidden">
                            <p className="text-[11px] font-bold truncate text-slate-700 dark:text-slate-300 pr-3">{att.name}</p>
                            <p className="text-[9px] text-slate-400 font-bold">{att.size}</p>
                          </div>
                        </div>

                        {/* Interactive Previews */}
                        <div className="mt-1.5 pt-1.5 border-t border-slate-100 dark:border-slate-900">
                          {att.type === 'image' && (
                            <img src={att.dataUrl} alt={att.name} className="max-h-32 w-full object-cover rounded-lg" />
                          )}
                          {att.type === 'audio' && (
                            <audio src={att.dataUrl} controls className="w-full h-6 scale-90 origin-left" />
                          )}
                          {att.type === 'video' && (
                            <video src={att.dataUrl} controls className="max-h-20 w-full rounded-lg" />
                          )}
                          {(att.type === 'pdf' || att.type === 'document') && (
                            <a href={att.dataUrl} download={att.name} className="text-[9px] text-indigo-600 dark:text-indigo-400 font-bold hover:underline flex items-center gap-1">
                              <Download size={8} /> Unduh File
                            </a>
                          )}
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              )}

              {/* Note Body Textarea */}
              <textarea 
                value={activeNote.content}
                onChange={(e) => handleUpdateNote('content', e.target.value)}
                placeholder="Tulis apa saja hari ini... Gunakan tombol AI Tools di atas untuk meringkas atau menerjemahkan konten Anda dengan cerdas."
                className="w-full flex-1 bg-transparent border-none outline-none resize-none focus:ring-0 text-xs leading-relaxed placeholder-slate-300 dark:placeholder-slate-700 text-slate-700 dark:text-slate-200"
              />
            </div>

            {/* Editor Footer / Attachment bar */}
            <div className="bg-white dark:bg-slate-950 border-t border-slate-200 dark:border-slate-800 p-3 flex justify-between items-center shrink-0">
              <div className="flex gap-1.5">
                <button 
                  onClick={() => fileInputRef.current?.click()}
                  className="flex items-center gap-1 hover:bg-slate-100 dark:hover:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 px-3 py-1.5 rounded-xl text-[11px] font-bold transition"
                  title="Lampirkan File Dokumen, Foto, Video atau PDF (Maksimal 1.5MB)"
                >
                  <Paperclip size={12} className="text-indigo-500" />
                  <span>File</span>
                </button>
                <input 
                  type="file" 
                  ref={fileInputRef} 
                  onChange={handleAttachmentUpload} 
                  className="hidden" 
                  multiple 
                  accept="image/*,audio/*,video/*,application/pdf,.doc,.docx,.txt"
                />

                <button 
                  onClick={() => audioInputRef.current?.click()}
                  className="flex items-center gap-1 hover:bg-slate-100 dark:hover:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 px-3 py-1.5 rounded-xl text-[11px] font-bold transition"
                  title="Lampirkan Audio Rekaman (Maksimal 1.5MB)"
                >
                  <Music size={12} className="text-emerald-500" />
                  <span>Audio</span>
                </button>
                <input 
                  type="file" 
                  ref={audioInputRef} 
                  onChange={handleAttachmentUpload} 
                  className="hidden" 
                  accept="audio/*"
                />
              </div>

              <div className="text-[9px] text-slate-400 font-bold uppercase tracking-wider">
                Diupdate: {new Date(activeNote.updatedAt).toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' })}
              </div>
            </div>

          </div>
        ) : (
          <div className="flex-1 flex flex-col items-center justify-center p-8 text-center bg-slate-50 dark:bg-slate-900/40">
            <Bot size={48} className="text-slate-300 dark:text-slate-700 mb-3 animate-pulse" />
            <h3 className="font-bold text-sm text-slate-700 dark:text-slate-200">Tidak Ada Catatan Aktif</h3>
            <p className="text-xs text-slate-400 mt-1 max-w-sm">
              Silakan pilih salah satu catatan di samping atau buat catatan baru menggunakan tombol di atas.
            </p>
            <button 
              onClick={handleCreateNote}
              className="mt-3 bg-indigo-600 hover:bg-indigo-700 text-white text-[11px] font-bold py-2 px-3.5 rounded-xl shadow-lg shadow-indigo-100 dark:shadow-none transition"
            >
              Buat Catatan Sekarang
            </button>
          </div>
        )}
      </main>

      {}
      <section className={`w-full md:w-80 flex-shrink-0 bg-white dark:bg-slate-950 border-l border-slate-200 dark:border-slate-800 flex flex-col ${isChatOpen && mobileView === 'chat' ? 'flex' : (isChatOpen ? 'hidden lg:flex' : 'hidden')}`}>
        {/* Assistant Header */}
        <div className="p-3.5 border-b border-slate-100 dark:border-slate-800/80 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="bg-indigo-100 dark:bg-indigo-950 p-1.5 rounded-lg text-indigo-600 dark:text-indigo-400">
              <Bot size={14} />
            </div>
            <div>
              <h3 className="font-bold text-xs text-slate-800 dark:text-slate-100">Smart AI Assistant</h3>
              <p className="text-[9px] text-emerald-500 font-bold flex items-center gap-1">
                <span className="w-1.5 h-1.5 rounded-full bg-emerald-500 inline-block animate-ping" /> Online
              </p>
            </div>
          </div>
          <div className="flex items-center gap-1">
            <button 
              onClick={() => {
                setChatMessages([{ role: 'assistant', text: 'Halo! Ada yang bisa saya bantu hari ini?' }]);
                showToast('Riwayat chat berhasil dibersihkan.');
              }}
              className="p-1 text-slate-400 hover:text-slate-600 rounded"
              title="Bersihkan Percakapan"
            >
              <RefreshCw size={12} />
            </button>
            <button 
              onClick={() => { 
                setIsChatOpen(false); 
                setMobileView('editor'); 
              }}
              className="p-1 text-slate-400 hover:text-rose-500 rounded"
              title="Tutup Chat"
            >
              <X size={14} />
            </button>
          </div>
        </div>

        {/* Workspace Active Note Reference Toggle */}
        {activeNote && (
          <div className="bg-indigo-50/50 dark:bg-slate-900 border-b border-slate-100 dark:border-slate-850 p-2 flex items-center justify-between text-[10px]">
            <span className="text-slate-500 dark:text-slate-400 truncate max-w-[150px] font-bold">
              Konteks: <strong>{activeNote.title}</strong>
            </span>
            <label className="relative inline-flex items-center cursor-pointer">
              <input 
                type="checkbox" 
                checked={includeActiveNoteInChat}
                onChange={() => setIncludeActiveNoteInChat(!includeActiveNoteInChat)}
                className="sr-only peer" 
              />
              <div className="w-6 h-3.5 bg-slate-200 peer-focus:outline-none rounded-full peer dark:bg-slate-700 peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-2.5 after:w-2.5 after:transition-all dark:border-slate-600 peer-checked:bg-indigo-600"></div>
              <span className="ml-1 text-slate-500 font-bold text-[9px]">Gunakan</span>
            </label>
          </div>
        )}

        {/* Chat Feed Messages list */}
        <div className="flex-1 overflow-y-auto p-3 space-y-3.5 scrollbar-thin">
          {chatMessages.map((msg, index) => (
            <div key={index} className={`flex flex-col ${msg.role === 'user' ? 'items-end' : 'items-start'}`}>
              <div className={`p-2.5 rounded-xl text-[11px] max-w-[85%] leading-relaxed ${
                msg.role === 'user' 
                  ? 'bg-indigo-600 text-white rounded-br-none' 
                  : 'bg-slate-100 dark:bg-slate-900 text-slate-800 dark:text-slate-200 rounded-bl-none border border-slate-200/50 dark:border-slate-800'
              }`}>
                {msg.text}
              </div>
            </div>
          ))}
          {isAiLoading && (
            <div className="flex items-center gap-1.5 text-[10px] text-slate-400 font-bold">
              <Bot size={12} className="animate-spin text-indigo-500" />
              <span>AI sedang mengetik...</span>
            </div>
          )}
          <div ref={chatEndRef} />
        </div>

        {/* Chat Input form */}
        <form onSubmit={handleSendChatMessage} className="p-2 border-t border-slate-200 dark:border-slate-850 flex gap-1.5 items-center shrink-0">
          <input 
            type="text" 
            placeholder="Tanyakan sesuatu pada AI..."
            value={chatInput}
            onChange={(e) => setChatInput(e.target.value)}
            disabled={isAiLoading}
            className="flex-1 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500 transition-all"
          />
          <button 
            type="submit" 
            disabled={isAiLoading || !chatInput.trim()}
            className="p-1.5 bg-indigo-600 hover:bg-indigo-700 disabled:opacity-50 text-white rounded-xl transition shrink-0"
          >
            <Send size={12} />
          </button>
        </form>
      </section>

      {/* Persistent AI Float toggle */}
      {!isChatOpen && (
        <button 
          onClick={() => setIsChatOpen(true)}
          className="fixed bottom-6 right-6 bg-gradient-to-tr from-indigo-500 to-violet-600 hover:from-indigo-600 hover:to-violet-700 text-white p-3 rounded-full shadow-xl transition-transform hover:scale-105 active:scale-95 z-40 hidden md:block"
          title="Buka AI Assistant"
        >
          <Bot size={20} className="animate-pulse" />
        </button>
      )}

      {}
      {showAuthModal && (
        <div className="fixed inset-0 bg-slate-900/40 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-2xl w-full max-w-md p-6 shadow-2xl animate-scale-up">
            
            <div className="flex items-center justify-between mb-4 border-b border-slate-100 dark:border-slate-900 pb-3">
              <h3 className="font-bold text-base text-slate-800 dark:text-slate-100 flex items-center gap-2">
                <ShieldCheck className="text-indigo-500" size={18} />
                <span>Otentikasi Akun Workspace</span>
              </h3>
              <button onClick={() => { setShowAuthModal(false); resetAuthForm(); }} className="p-1 rounded hover:bg-slate-100 dark:hover:bg-slate-900 text-slate-400 hover:text-slate-600">
                <X size={18} />
              </button>
            </div>

            {/* Auth Tabs selection */}
            <div className="flex border-b border-slate-100 dark:border-slate-800 mb-4 p-1 bg-slate-50 dark:bg-slate-900 rounded-xl">
              <button
                type="button"
                onClick={() => setAuthTab('login')}
                className={`flex-1 py-1.5 text-xs font-bold rounded-lg transition-all ${authTab === 'login' ? 'bg-white dark:bg-slate-800 text-indigo-600 dark:text-indigo-400 shadow-sm' : 'text-slate-500 hover:text-slate-700'}`}
              >
                Masuk (Login)
              </button>
              <button
                type="button"
                onClick={() => setAuthTab('register')}
                className={`flex-1 py-1.5 text-xs font-bold rounded-lg transition-all ${authTab === 'register' ? 'bg-white dark:bg-slate-800 text-indigo-600 dark:text-indigo-400 shadow-sm' : 'text-slate-500 hover:text-slate-700'}`}
              >
                Daftar (Register)
              </button>
            </div>

            {/* Auth Form Submission */}
            <form onSubmit={handleEmailAuthSubmit} className="space-y-4">
              {authTab === 'register' && (
                <div>
                  <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Nama Lengkap</label>
                  <div className="relative">
                    <UserIcon className="absolute left-3 top-2.5 text-slate-400" size={14} />
                    <input 
                      type="text" 
                      placeholder="Masukkan nama Anda..."
                      value={nameInput}
                      onChange={(e) => setNameInput(e.target.value)}
                      className="w-full pl-9 pr-3 py-2 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500"
                    />
                  </div>
                </div>
              )}

              <div>
                <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Email Address</label>
                <div className="relative">
                  <Mail className="absolute left-3 top-2.5 text-slate-400" size={14} />
                  <input 
                    type="email" 
                    placeholder="nama@email.com"
                    value={emailInput}
                    onChange={(e) => setEmailInput(e.target.value)}
                    className="w-full pl-9 pr-3 py-2 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500"
                  />
                </div>
              </div>

              <div>
                <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Password</label>
                <div className="relative">
                  <Key className="absolute left-3 top-2.5 text-slate-400" size={14} />
                  <input 
                    type="password" 
                    placeholder="••••••••"
                    value={passwordInput}
                    onChange={(e) => setPasswordInput(e.target.value)}
                    className="w-full pl-9 pr-3 py-2 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500"
                  />
                </div>
              </div>

              <button
                type="submit"
                disabled={isAiLoading}
                className="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 rounded-xl text-xs shadow-md transition-all flex items-center justify-center gap-1"
              >
                {isAiLoading && <RefreshCw size={12} className="animate-spin" />}
                <span>{authTab === 'register' ? 'Buat Akun Sekarang' : 'Masuk ke Akun'}</span>
              </button>
            </form>

            <div className="relative flex py-3 items-center">
              <div className="flex-grow border-t border-slate-100 dark:border-slate-800"></div>
              <span className="flex-shrink mx-3 text-[10px] text-slate-400 font-bold uppercase tracking-widest">Atau</span>
              <div className="flex-grow border-t border-slate-100 dark:border-slate-800"></div>
            </div>

            {/* Google Sign In action */}
            <button
              onClick={handleGoogleLogin}
              disabled={isAiLoading}
              className="w-full flex items-center justify-center gap-2 bg-white hover:bg-slate-50 dark:bg-slate-900 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-800 py-2.5 px-3 rounded-xl text-xs font-semibold shadow-sm transition-all duration-150 active:scale-[0.98] disabled:opacity-50"
            >
              <svg className="w-4 h-4 shrink-0" viewBox="0 0 24 24">
                <path fill="#4285F4" d="M23.745 12.27c0-.7-.06-1.4-.19-2.07H12v3.92h6.61c-.29 1.5-.1.1.14 1.15-.55 1.15-1.4 2.1-2.4 2.76v2.3h3.86c2.26-2.08 3.53-5.14 3.53-8.06z"/>
                <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.86-2.3c-1.08.72-2.45 1.16-4.07 1.16-3.11 0-5.74-2.11-6.68-4.96H1.21v2.38C3.18 21.3 7.31 24 12 24z"/>
                <path fill="#FBBC05" d="M5.32 14.99c-.24-.72-.38-1.49-.38-2.29s.14-1.57.38-2.29V8.03H1.21C.44 9.57 0 11.24 0 13s.44 3.43 1.21 4.97l4.11-2.98z"/>
                <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.43-3.43C17.95 1.19 15.24 0 12 0 7.31 0 3.18 2.7 1.21 6.62l4.11 2.98c.94-2.85 3.57-4.96 6.68-4.96z"/>
              </svg>
              <span>Sambung via Akun Google</span>
            </button>
          </div>
        </div>
      )}

      {}
      {showImageLab && (
        <div className="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center z-50 p-4 overflow-y-auto">
          <div className="bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-2xl w-full max-w-2xl p-6 shadow-2xl animate-scale-up max-h-[90vh] flex flex-col">
            
            <div className="flex items-center justify-between border-b border-slate-100 dark:border-slate-900 pb-3 flex-shrink-0">
              <h3 className="font-bold text-base text-slate-850 dark:text-slate-50 flex items-center gap-2">
                <Wand2 className="text-indigo-600 animate-pulse" size={18} />
                <span>AI Image Lab Suite</span>
              </h3>
              <button 
                onClick={() => { setShowImageLab(false); setGeneratedImageUrl(''); }} 
                className="p-1 rounded hover:bg-slate-100 dark:hover:bg-slate-900 text-slate-400 hover:text-rose-500 transition"
              >
                <X size={20} />
              </button>
            </div>

            {/* GATED GATEWAY LOGIC PROTECTION: Lock Screen for Anonymous/Unauthenticated Users */}
            {!user || user.isAnonymous ? (
              <div className="flex-1 flex flex-col items-center justify-center py-10 px-4 text-center">
                <div className="bg-rose-50 dark:bg-rose-950/40 p-4 rounded-full border border-rose-100 dark:border-rose-900 mb-4 animate-bounce-short">
                  <Lock size={36} className="text-rose-600 dark:text-rose-400" />
                </div>
                <h4 className="font-bold text-sm text-slate-800 dark:text-slate-100">AI Image Lab Terproteksi</h4>
                <p className="text-xs text-slate-400 mt-1 max-w-sm mb-6 leading-relaxed">
                  Pembuatan & pengeditan gambar via AI memerlukan daya komputasi tinggi. Silakan buat akun atau masuk terlebih dahulu untuk mengakses fitur premium ini.
                </p>

                {/* Inline Access Form Onboard right inside the Locked Lab Screen! */}
                <div className="bg-slate-50 dark:bg-slate-900/80 p-4 rounded-xl border border-slate-200/60 dark:border-slate-800 w-full max-w-xs">
                  <p className="text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-3">Login Instan di Sini</p>
                  <div className="flex flex-col gap-2">
                    <button 
                      onClick={() => { setShowAuthModal(true); setAuthTab('login'); }}
                      className="w-full bg-indigo-600 hover:bg-indigo-700 text-white py-1.5 px-3 rounded-lg text-xs font-bold transition"
                    >
                      Masuk via Email
                    </button>
                    <button 
                      onClick={() => { setShowAuthModal(true); setAuthTab('register'); }}
                      className="w-full bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 py-1.5 px-3 rounded-lg text-xs font-bold transition"
                    >
                      Daftar Akun Baru
                    </button>
                    <div className="relative flex py-1.5 items-center">
                      <div className="flex-grow border-t border-slate-200 dark:border-slate-800"></div>
                      <span className="flex-shrink mx-2 text-[8px] text-slate-400 font-bold">atau</span>
                      <div className="flex-grow border-t border-slate-200 dark:border-slate-800"></div>
                    </div>
                    <button 
                      onClick={handleGoogleLogin}
                      className="w-full flex items-center justify-center gap-1.5 bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 py-1.5 rounded-lg text-xs font-semibold shadow-sm transition"
                    >
                      <svg className="w-3.5 h-3.5" viewBox="0 0 24 24">
                        <path fill="#4285F4" d="M23.745 12.27c0-.7-.06-1.4-.19-2.07H12v3.92h6.61c-.29 1.5-.1.1.14 1.15-.55 1.15-1.4 2.1-2.4 2.76v2.3h3.86c2.26-2.08 3.53-5.14 3.53-8.06z"/>
                        <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.86-2.3c-1.08.72-2.45 1.16-4.07 1.16-3.11 0-5.74-2.11-6.68-4.96H1.21v2.38C3.18 21.3 7.31 24 12 24z"/>
                        <path fill="#FBBC05" d="M5.32 14.99c-.24-.72-.38-1.49-.38-2.29s.14-1.57.38-2.29V8.03H1.21C.44 9.57 0 11.24 0 13s.44 3.43 1.21 4.97l4.11-2.98z"/>
                        <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.43-3.43C17.95 1.19 15.24 0 12 0 7.31 0 3.18 2.7 1.21 6.62l4.11 2.98c.94-2.85 3.57-4.96 6.68-4.96z"/>
                      </svg>
                      <span>Google Login</span>
                    </button>
                  </div>
                </div>

              </div>
            ) : (
              <div className="flex-1 overflow-y-auto py-4 space-y-4 pr-1">
                
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  
                  {/* Left Column Controls */}
                  <form onSubmit={handleGenerateImageSubmit} className="space-y-4">
                    
                    {/* Action Selector: New Image or Edit Image */}
                    <div>
                      <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1.5">Aksi AI Lab</label>
                      <div className="grid grid-cols-2 gap-2">
                        <button
                          type="button"
                          onClick={() => { setImageLabAction('generate'); setSelectedBaseImageId(''); }}
                          className={`py-1.5 px-3 rounded-xl border text-xs font-bold transition ${imageLabAction === 'generate' ? 'bg-indigo-50 border-indigo-200 text-indigo-700 dark:bg-indigo-950/40 dark:border-indigo-900 dark:text-indigo-300' : 'bg-white border-slate-200 hover:bg-slate-50 dark:bg-slate-900 dark:border-slate-800 text-slate-500'}`}
                        >
                          Buat Gambar Baru
                        </button>
                        <button
                          type="button"
                          onClick={() => setImageLabAction('edit')}
                          className={`py-1.5 px-3 rounded-xl border text-xs font-bold transition ${imageLabAction === 'edit' ? 'bg-indigo-50 border-indigo-200 text-indigo-700 dark:bg-indigo-950/40 dark:border-indigo-900 dark:text-indigo-300' : 'bg-white border-slate-200 hover:bg-slate-50 dark:bg-slate-900 dark:border-slate-800 text-slate-500'}`}
                        >
                          Edit Lampiran Catatan
                        </button>
                      </div>
                    </div>

                    {/* Image Attachment selection for Image editing (Complies with gemini-3.1-flash-image-preview image-to-image) */}
                    {imageLabAction === 'edit' && (
                      <div>
                        <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Pilih Gambar dari Catatan</label>
                        {activeNote?.attachments?.filter(a => a.type === 'image').length === 0 ? (
                          <div className="p-3 bg-rose-50 dark:bg-rose-950/30 border border-rose-100 dark:border-rose-900 rounded-xl text-center text-[10px] font-semibold text-rose-600 dark:text-rose-400">
                            Silakan unggah gambar ke lampiran catatan terlebih dahulu untuk mengedit.
                          </div>
                        ) : (
                          <div className="grid grid-cols-3 gap-2 max-h-24 overflow-y-auto p-1 border border-slate-100 dark:border-slate-850 rounded-xl bg-slate-50/50 dark:bg-slate-900/30">
                            {activeNote?.attachments?.filter(a => a.type === 'image').map(img => (
                              <div 
                                key={img.id}
                                onClick={() => setSelectedBaseImageId(img.id)}
                                className={`relative aspect-square rounded-lg overflow-hidden border-2 cursor-pointer transition ${selectedBaseImageId === img.id ? 'border-indigo-500 scale-95 shadow' : 'border-transparent hover:border-slate-300'}`}
                              >
                                <img src={img.dataUrl} className="w-full h-full object-cover" alt="Source" />
                                {selectedBaseImageId === img.id && (
                                  <div className="absolute inset-0 bg-indigo-600/20 flex items-center justify-center text-white font-bold text-[10px]">
                                    Terpilih
                                  </div>
                                )}
                              </div>
                            ))}
                          </div>
                        )}
                      </div>
                    )}

                    {/* Prompt input field */}
                    <div>
                      <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Prompt Instruksi AI</label>
                      <textarea
                        value={imageLabPrompt}
                        onChange={(e) => setImageLabPrompt(e.target.value)}
                        placeholder={imageLabAction === 'edit' ? "Contoh: 'Ubah latar belakang menjadi pantai tropis' atau 'Jadikan gambar ini bergaya kartun'" : "Contoh: 'Sebuah istana futuristik dari kaca di planet neon, kualitas tinggi 3D rendering'"}
                        rows={3}
                        className="w-full border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900 rounded-xl p-2.5 text-xs focus:outline-none focus:ring-1 focus:ring-indigo-500 placeholder-slate-400"
                      />
                    </div>

                    {/* Model & Aspect Ratio selector choices */}
                    <div className="grid grid-cols-2 gap-2">
                      <div>
                        <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Model AI</label>
                        <select
                          value={imageLabModel}
                          onChange={(e) => setImageLabModel(e.target.value)}
                          className="w-full border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 rounded-xl p-2 text-xs focus:outline-none"
                        >
                          <option value="imagen-4.0-generate-001">Imagen 4.0 (Superb Text-To-Image)</option>
                          <option value="gemini-3.1-flash-image-preview">Gemini 3.1 Image (Fast & Responsive)</option>
                        </select>
                      </div>
                      <div className="flex flex-col justify-end">
                        <button
                          type="submit"
                          disabled={isGeneratingImage || (imageLabAction === 'edit' && !selectedBaseImageId)}
                          className="w-full bg-gradient-to-tr from-indigo-500 to-violet-600 hover:from-indigo-600 hover:to-violet-700 text-white font-bold py-2.5 rounded-xl text-xs transition shadow-md disabled:opacity-50 flex items-center justify-center gap-1"
                        >
                          <Sparkles size={12} className={isGeneratingImage ? "animate-spin" : ""} />
                          <span>{imageLabAction === 'edit' ? 'Terapkan Edit AI' : 'Mulai Menghasilkan'}</span>
                        </button>
                      </div>
                    </div>

                  </form>

                  {/* Right Column: AI Live canvas Preview */}
                  <div className="bg-slate-50 dark:bg-slate-900 border border-slate-200/60 dark:border-slate-850 rounded-2xl p-4 flex flex-col justify-between min-h-[250px] relative">
                    
                    <div className="flex-1 flex flex-col items-center justify-center text-center">
                      {isGeneratingImage ? (
                        <div className="space-y-3">
                          <Bot size={40} className="text-indigo-500 animate-bounce mx-auto" />
                          <p className="text-xs font-bold text-slate-600 dark:text-slate-300">Kanvas sedang dimatangkan oleh Gemini AI...</p>
                          <p className="text-[10px] text-slate-400">Harap tunggu sekitar 10-15 detik.</p>
                        </div>
                      ) : generatedImageUrl ? (
                        <div className="relative rounded-xl overflow-hidden shadow-lg max-h-56 w-full max-w-xs border border-slate-200 dark:border-slate-800 aspect-square">
                          <img src={generatedImageUrl} alt="AI Generated Output" className="w-full h-full object-cover" />
                        </div>
                      ) : (
                        <div className="text-slate-400 dark:text-slate-600">
                          <ImageIcon size={48} className="mx-auto mb-2 opacity-50" />
                          <p className="text-xs font-semibold">Pratinjau Hasil Gambar AI</p>
                          <p className="text-[10px] mt-1">Isi formulir di sebelah kiri untuk melukis ide Anda.</p>
                        </div>
                      )}
                    </div>

                    {generatedImageUrl && (
                      <div className="mt-4 pt-3 border-t border-slate-100 dark:border-slate-800 flex justify-end gap-2 flex-shrink-0">
                        <button
                          onClick={() => setGeneratedImageUrl('')}
                          className="px-3 py-1.5 border border-slate-200 dark:border-slate-800 rounded-xl text-xs font-semibold hover:bg-slate-100 dark:hover:bg-slate-900 transition"
                        >
                          Buang
                        </button>
                        <button
                          onClick={handleSaveGeneratedImage}
                          className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs px-4 py-1.5 rounded-xl transition shadow"
                        >
                          📥 Lampirkan ke Catatan
                        </button>
                      </div>
                    )}

                  </div>

                </div>

              </div>
            )}

            <div className="border-t border-slate-100 dark:border-slate-900 pt-3 mt-3 flex-shrink-0 flex justify-between items-center text-[9px] text-slate-400 font-bold uppercase tracking-widest">
              <span>Status Keamanan: {(!user || user.isAnonymous) ? '🔒 Protected Guard' : '✅ Verified Access'}</span>
              <span>Model Endpoint: Imagen 4.0 & Gemini 3.1</span>
            </div>

          </div>
        </div>
      )}

      {}
      {showLabelManager && (
        <div className="fixed inset-0 bg-slate-900/40 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-2xl w-full max-w-sm p-4 shadow-2xl animate-scale-up">
            <div className="flex items-center justify-between mb-3 border-b border-slate-100 dark:border-slate-900 pb-2">
              <h3 className="font-bold text-sm text-slate-800 dark:text-slate-100 flex items-center gap-1.5">
                <Tag size={14} className="text-indigo-500" /> Kelola Label Kategori
              </h3>
              <button onClick={() => setShowLabelManager(false)} className="p-1 rounded hover:bg-slate-100 dark:hover:bg-slate-900 text-slate-400 hover:text-slate-600">
                <X size={14} />
              </button>
            </div>

            <div className="space-y-3">
              <div className="flex gap-1.5">
                <input 
                  type="text" 
                  placeholder="Nama label baru..."
                  value={newLabelInput}
                  onChange={(e) => setNewLabelInput(e.target.value)}
                  className="flex-1 border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900 rounded-xl px-2.5 py-1.5 text-xs focus:outline-none"
                />
                <button 
                  onClick={() => {
                    const trimmed = newLabelInput.trim();
                    if (trimmed && !labels.includes(trimmed)) {
                      setLabels([...labels, trimmed]);
                      setNewLabelInput('');
                      showToast(`Label "${trimmed}" ditambahkan.`);
                    }
                  }}
                  className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs px-3 rounded-xl"
                >
                  Tambah
                </button>
              </div>

              <div className="max-h-40 overflow-y-auto space-y-1 pr-1">
                {labels.filter(l => l !== 'Archive').map(label => (
                  <div key={label} className="flex justify-between items-center p-2 rounded-lg bg-slate-50 dark:bg-slate-900 hover:bg-slate-100 text-xs">
                    <span className="font-bold">{label}</span>
                    <button 
                      onClick={() => {
                        setLabels(labels.filter(l => l !== label));
                        setNotes(prevNotes => prevNotes.map(n => ({
                          ...n,
                          labels: n.labels.filter(l => l !== label)
                        })));
                        showToast(`Label "${label}" dihapus.`);
                      }}
                      className="text-rose-500 hover:text-rose-700 p-1"
                    >
                      <Trash2 size={12} />
                    </button>
                  </div>
                ))}
              </div>
            </div>

            <button 
              onClick={() => setShowLabelManager(false)}
              className="mt-4 w-full bg-slate-100 dark:bg-slate-900 hover:bg-slate-200 dark:hover:bg-slate-800/80 text-slate-700 dark:text-slate-300 font-bold py-1.5 rounded-xl text-xs transition"
            >
              Selesai & Tutup
            </button>
          </div>
        </div>
      )}

      {}
      {showBackupModal && (
        <div className="fixed inset-0 bg-slate-900/40 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-2xl w-full max-w-sm p-4 shadow-2xl animate-scale-up">
            <div className="flex items-center justify-between mb-3 border-b border-slate-100 dark:border-slate-900 pb-2">
              <h3 className="font-bold text-sm text-slate-800 dark:text-slate-100 flex items-center gap-1.5">
                <ShieldCheck size={14} className="text-indigo-500" /> Akun & Sinkronisasi
              </h3>
              <button onClick={() => setShowBackupModal(false)} className="p-1 rounded hover:bg-slate-100 dark:hover:bg-slate-900 text-slate-400 hover:text-slate-600">
                <X size={14} />
              </button>
            </div>

            <div className="space-y-3">
              {/* Profile Card & Complete Unique User Discoverability ID */}
              <div className="p-3 bg-slate-50 dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800">
                <h4 className="text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-2">Informasi Keanggotaan</h4>
                <div className="flex items-center gap-2 mb-2">
                  <img 
                    src={user?.photoURL || `https://api.dicebear.com/7.x/identicon/svg?seed=${user?.uid || 'guest'}`} 
                    alt="User" 
                    className="w-10 h-10 rounded-full bg-indigo-50"
                  />
                  <div>
                    <p className="text-xs font-bold text-slate-800 dark:text-slate-100">{user?.displayName || "Pengguna Tamu"}</p>
                    <p className="text-[10px] text-slate-400">{user?.email || "Catatan disimpan secara lokal"}</p>
                  </div>
                </div>

                {user && (
                  <div className="mt-2.5 pt-2 border-t border-slate-200/60 dark:border-slate-800">
                    <p className="text-[9px] font-bold text-slate-400 uppercase tracking-wider mb-1">Identitas Penyelidik (UID Lengkap):</p>
                    <div className="flex items-center gap-1 bg-white dark:bg-slate-950 p-1.5 rounded-lg border border-slate-200 dark:border-slate-850">
                      <code className="text-[9px] font-mono break-all text-indigo-600 dark:text-indigo-400 flex-1 select-all">
                        {user.uid}
                      </code>
                      <button 
                        onClick={() => {
                          navigator.clipboard.writeText(user.uid);
                          showToast("User ID disalin ke papan klip!");
                        }}
                        className="p-1 hover:bg-slate-100 dark:hover:bg-slate-900 text-slate-500 hover:text-indigo-500 rounded transition shrink-0"
                        title="Salin UID"
                      >
                        <Copy size={12} />
                      </button>
                    </div>
                  </div>
                )}
              </div>

              <p className="text-[11px] text-slate-500 dark:text-slate-400 leading-relaxed">
                Anda juga dapat mengekspor semua catatan, label, dan lampiran Anda sebagai file JSON cadangan terenkripsi secara lokal.
              </p>

              <div className="grid grid-cols-1 gap-2">
                {/* Export Card */}
                <button 
                  onClick={handleExportData}
                  className="flex items-center gap-2.5 bg-indigo-50 dark:bg-indigo-950/40 hover:bg-indigo-100/70 p-3 rounded-xl border border-indigo-100 dark:border-indigo-900 text-left transition"
                >
                  <Download size={16} className="text-indigo-600" />
                  <div>
                    <h4 className="text-xs font-bold text-indigo-900 dark:text-indigo-200">Ekspor File JSON</h4>
                    <p className="text-[9px] text-indigo-500 dark:text-indigo-400">Unduh database catatan ke komputer Anda.</p>
                  </div>
                </button>

                {/* Import File Button */}
                <label className="flex items-center gap-2.5 bg-slate-50 dark:bg-slate-900 hover:bg-slate-100 p-3 rounded-xl border border-slate-200 dark:border-slate-800 text-left transition cursor-pointer">
                  <Upload size={16} className="text-emerald-500" />
                  <div>
                    <h4 className="text-xs font-bold text-slate-700 dark:text-slate-200">Pulihkan dari Cadangan</h4>
                    <p className="text-[9px] text-slate-400">Pilih file JSON cadangan untuk ditimpa.</p>
                  </div>
                  <input 
                    type="file" 
                    accept=".json" 
                    onChange={handleImportData} 
                    className="hidden" 
                  />
                </label>
              </div>
            </div>

            <button 
              onClick={() => setShowBackupModal(false)}
              className="mt-4 w-full bg-slate-100 dark:bg-slate-900 hover:bg-slate-200 dark:hover:bg-slate-800/80 text-slate-700 dark:text-slate-300 font-bold py-1.5 rounded-xl text-xs transition"
            >
              Kembali
            </button>
          </div>
        </div>
      )}

      {/* Unauthorized Domain Error Modal */}
      {showAuthDomainErrorModal && (
        <div className="fixed inset-0 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-2xl w-full max-w-md p-5 shadow-2xl animate-scale-up">
            <div className="flex items-start gap-3 mb-4">
              <div className="p-2.5 bg-rose-100 dark:bg-rose-950 text-rose-600 dark:text-rose-400 rounded-xl shrink-0">
                <AlertCircle size={24} />
              </div>
              <div>
                <h3 className="font-bold text-base text-slate-850 dark:text-slate-50">
                  Domain Google OAuth Belum Terdaftar
                </h3>
                <p className="text-xs text-slate-400 mt-1">
                  Firebase menolak login Google dari domain sandbox ini demi keamanan.
                </p>
              </div>
            </div>

            <div className="space-y-4">
              {/* Opsi Rekomendasi Instan */}
              <div className="p-3 bg-indigo-50/50 dark:bg-indigo-950/30 border border-indigo-100 dark:border-indigo-900/60 rounded-xl text-xs">
                <p className="font-bold text-indigo-900 dark:text-indigo-200 mb-1">🚀 Solusi Instan Tanpa Setup:</p>
                <p className="text-slate-600 dark:text-indigo-300 leading-relaxed mb-2.5">
                  Gunakan fitur **Daftar / Masuk dengan Email & Password**. Metode ini tidak dibatasi oleh domain dan bisa langsung Anda gunakan sekarang juga!
                </p>
                <button
                  onClick={() => {
                    setShowAuthDomainErrorModal(false);
                    setShowAuthModal(true);
                    setAuthTab('register');
                  }}
                  className="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-1.5 px-3 rounded-lg text-[11px] transition shadow-sm"
                >
                  Daftar Instan via Email & Password
                </button>
              </div>

              {/* Opsi Setup Firebase Manual */}
              <div className="p-3.5 bg-slate-50 dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-850 text-[11px] text-slate-600 dark:text-slate-300 space-y-2">
                <p className="font-bold text-slate-700 dark:text-slate-200">Atau Atasi di Firebase Console Anda:</p>
                <ol className="list-decimal list-inside space-y-1 text-slate-500 dark:text-slate-400 leading-relaxed">
                  <li>Buka **Firebase Console** proyek Anda.</li>
                  <li>Masuk ke **Authentication** &gt; tab **Settings** &gt; **Authorized domains**.</li>
                  <li>Klik **Add domain** dan masukkan domain sandbox di bawah ini:</li>
                </ol>
                
                <div className="flex items-center gap-1.5 bg-white dark:bg-slate-950 p-2 rounded-lg border border-slate-200 dark:border-slate-850 mt-1.5">
                  <code className="text-[9px] font-mono break-all text-indigo-600 dark:text-indigo-400 flex-1 select-all">
                    {unauthorizedDomain}
                  </code>
                  <button 
                    type="button"
                    onClick={() => {
                      navigator.clipboard.writeText(unauthorizedDomain);
                      showToast("Domain disalin ke papan klip!");
                    }}
                    className="p-1 hover:bg-slate-100 dark:hover:bg-slate-900 text-slate-500 hover:text-indigo-500 rounded transition shrink-0"
                    title="Salin Domain"
                  >
                    <Copy size={12} />
                  </button>
                </div>
              </div>

              <div className="flex flex-col gap-1.5 pt-1">
                <button 
                  onClick={() => {
                    setShowAuthDomainErrorModal(false);
                    triggerMockLogin();
                  }}
                  className="w-full border border-slate-200 dark:border-slate-800 hover:bg-slate-50 dark:hover:bg-slate-900 text-slate-700 dark:text-slate-300 font-semibold py-1.5 rounded-xl text-xs transition"
                >
                  Gunakan Mode Simulasi (Mock Mode)
                </button>
                
                <button 
                  onClick={() => setShowAuthDomainErrorModal(false)}
                  className="w-full bg-slate-100 dark:bg-slate-900 hover:bg-slate-200 text-slate-500 font-bold py-1.5 rounded-xl text-xs transition"
                >
                  Tutup
                </button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Operation Not Allowed Error Modal */}
      {showOperationNotAllowedModal && (
        <div className="fixed inset-0 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-slate-950 border border-slate-200 dark:border-slate-800 rounded-2xl w-full max-w-md p-5 shadow-2xl animate-scale-up">
            <div className="flex items-start gap-3 mb-4">
              <div className="p-2.5 bg-rose-100 dark:bg-rose-950 text-rose-600 dark:text-rose-400 rounded-xl shrink-0">
                <AlertCircle size={24} />
              </div>
              <div>
                <h3 className="font-bold text-base text-slate-850 dark:text-slate-50">
                  Pendaftaran Email Belum Aktif
                </h3>
                <p className="text-xs text-slate-400 mt-1">
                  Metode masuk dengan Email &amp; Password dinonaktifkan di Firebase Console Anda.
                </p>
              </div>
            </div>

            <div className="space-y-4">
              <div className="p-3.5 bg-slate-50 dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-850 text-[11px] text-slate-600 dark:text-slate-300 space-y-2">
                <p className="font-bold text-slate-700 dark:text-slate-200">Cara Mengaktifkannya di Firebase Console:</p>
                <ol className="list-decimal list-inside space-y-1 text-slate-500 dark:text-slate-400 leading-relaxed">
                  <li>Buka **Firebase Console** proyek Anda (`smartnotes-93774`).</li>
                  <li>Di sebelah kiri, masuk ke menu **Build** &gt; **Authentication**.</li>
                  <li>Klik tab **Sign-in method** di bagian atas.</li>
                  <li>Klik **Add new provider** dan pilih **Email/Password**.</li>
                  <li>Aktifkan toggle **Email/Password** (paling atas) dan klik **Save (Simpan)**.</li>
                </ol>
              </div>

              <div className="flex flex-col gap-1.5 pt-1">
                <button 
                  onClick={() => {
                    setShowOperationNotAllowedModal(false);
                    triggerMockLogin();
                  }}
                  className="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 rounded-xl text-xs transition shadow-md"
                >
                  Gunakan Mode Simulasi (Uji Coba Visual)
                </button>
                
                <button 
                  onClick={() => {
                    setShowOperationNotAllowedModal(false);
                    setShowAuthModal(true);
                  }}
                  className="w-full border border-slate-200 dark:border-slate-800 hover:bg-slate-50 dark:hover:bg-slate-900 text-slate-700 dark:text-slate-300 font-semibold py-1.5 rounded-xl text-xs transition"
                >
                  Coba Lagi Setelah Diaktifkan
                </button>
              </div>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}