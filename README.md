# Goal-app
// Goal Tracker App — React single-file example (Tailwind + Framer Motion + Firebase Auth + Firestore)
// Fixed: robust Firebase initialization to avoid "Component auth has not been registered yet" errors
// Add your Firebase config below. If you're using React Native, see the note — react-native-firebase is required.

import React, { useEffect, useRef, useState } from "react";
import { motion } from "framer-motion";

// Firebase (modular v9+)
import { initializeApp, getApps, getApp } from "firebase/app";
import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  onAuthStateChanged,
} from "firebase/auth";
import {
  getFirestore,
  collection,
  addDoc,
  doc,
  updateDoc,
  deleteDoc,
  query,
  where,
  onSnapshot,
} from "firebase/firestore";

// ---------- CONFIG: paste your Firebase config here ----------
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID",
};
// ---------------------------------------------------------------

// Helper: detect bare-minimum "placeholder" config so we can warn the developer.
function isPlaceholderConfig(cfg) {
  if (!cfg) return true;
  return Object.values(cfg).some((v) => typeof v !== "string" || v.startsWith("YOUR_"));
}

export default function GoalTrackerApp() {
  // firebase references stored in refs so we don't retrigger renders
  const firebaseAppRef = useRef(null);
  const authRef = useRef(null);
  const dbRef = useRef(null);

  // auth state
  const [user, setUser] = useState(null);
  const [loadingAuth, setLoadingAuth] = useState(true);
  const [firebaseReady, setFirebaseReady] = useState(false);
  const [firebaseError, setFirebaseError] = useState(null);

  // UI states
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [goals, setGoals] = useState([]);
  const [goalName, setGoalName] = useState("");
  const [target, setTarget] = useState("");
  const [theme, setTheme] = useState(() => {
    try {
      return localStorage.getItem("theme") || "light";
    } catch (e) {
      return "light";
    }
  });

  // Initialize Firebase safely (runs only in browser environment)
  useEffect(() => {
    // If running in a non-browser environment (SSR) bail out.
    if (typeof window === "undefined") {
      setFirebaseError(new Error("Not running in a browser environment"));
      setLoadingAuth(false);
      return;
    }

    // Quick developer check: are they still using placeholder config?
    if (isPlaceholderConfig(firebaseConfig)) {
      setFirebaseError(new Error("Firebase config object still contains placeholder values. Replace with your project's config."));
      setLoadingAuth(false);
      return;
    }

    try {
      // initialize app only once
      const app = getApps().length ? getApp() : initializeApp(firebaseConfig);
      firebaseAppRef.current = app;

      // Try to initialize Auth & Firestore. Wrap in try/catch because
      // environments like React Native (without proper native modules)
      // will throw "Component auth has not been registered yet" if the
      // platform expects a different firebase implementation.
      try {
        authRef.current = getAuth(app);
        dbRef.current = getFirestore(app);
      } catch (inner) {
        // If auth initialization fails, surface the error but keep the app running.
        console.warn("Firebase auth/db initialization error:", inner);
        setFirebaseError(inner);
        // set loading false so the UI can render meaningful instructions
        setLoadingAuth(false);
        return;
      }

      setFirebaseReady(true);

      // subscribe to auth state only if auth was created
      const unsub = onAuthStateChanged(authRef.current, (u) => {
        setUser(u);
        setLoadingAuth(false);
      });

      return () => unsub();
    } catch (e) {
      console.error("Firebase init failed:", e);
      setFirebaseError(e);
      setLoadingAuth(false);
    }
  }, []);

  // persist theme
  useEffect(() => {
    try {
      document.documentElement.classList.toggle("dark", theme === "dark");
      localStorage.setItem("theme", theme);
    } catch (e) {
      // ignore storage errors (e.g., private mode)
    }
  }, [theme]);

  // subscribe to user's goals in Firestore
  useEffect(() => {
    // only run if we have a logged-in user and firestore ref
    if (!user || !dbRef.current) {
      setGoals([]);
      return;
    }

    try {
      const q = query(collection(dbRef.current, "goals"), where("uid", "==", user.uid));
      const unsub = onSnapshot(q, (snap) => {
        const arr = [];
        snap.forEach((d) => arr.push({ id: d.id, ...d.data() }));
        setGoals(arr);
      });
      return () => unsub();
    } catch (e) {
      console.warn("Failed to subscribe to goals:", e);
    }
  }, [user]);

  // Auth helpers
  async function handleSignup() {
    if (!authRef.current) return alert("Auth is not initialized. If you're running this in React Native, use react-native-firebase/auth.");
    try {
      await createUserWithEmailAndPassword(authRef.current, email.trim(), password);
      setEmail("");
      setPassword("");
    } catch (e) {
      alert(e.message);
    }
  }

  async function handleLogin() {
    if (!authRef.current) return alert("Auth is not initialized. If you're running this in React Native, use react-native-firebase/auth.");
    try {
      await signInWithEmailAndPassword(authRef.current, email.trim(), password);
      setEmail("");
      setPassword("");
    } catch (e) {
      alert(e.message);
    }
  }

  async function handleLogout() {
    if (!authRef.current) return alert("Auth is not initialized.");
    await signOut(authRef.current);
  }

  // Goals CRUD
  async function addGoal() {
    if (!goalName || !target) return alert("Please enter goal name and numeric target");
    if (!dbRef.current || !user) return alert("Database or user is not available.");

    const payload = {
      name: goalName,
      target: Number(target),
      progress: 0,
      uid: user.uid,
      createdAt: Date.now(),
    };
    try {
      await addDoc(collection(dbRef.current, "goals"), payload);
      setGoalName("");
      setTarget("");
    } catch (e) {
      alert(e.message);
    }
  }

  async function updateProgress(id, amount) {
    if (!dbRef.current) return alert("Database is not initialized.");
    const ref = doc(dbRef.current, "goals", id);
    const g = goals.find((x) => x.id === id);
    if (!g) return;
    const next = Math.min(g.target, (g.progress || 0) + amount);
    await updateDoc(ref, { progress: next });
  }

  async function deleteGoal(id) {
    if (!dbRef.current) return alert("Database is not initialized.");
    if (!confirm("Delete this goal?")) return;
    await deleteDoc(doc(dbRef.current, "goals", id));
  }

  // small helper: format percent (defensive)
  const pct = (g) => {
    try {
      return Math.round(((g.progress || 0) / g.target) * 100 || 0);
    } catch (e) {
      return 0;
    }
  };

  // ---------- UI ----------
  // If Firebase failed to initialize, show helpful instructions instead of crashing
  if (firebaseError) {
    return (
      <div className="min-h-screen p-6 flex items-center justify-center bg-gray-50 dark:bg-gray-900">
        <div className="max-w-2xl bg-white dark:bg-gray-800 rounded-2xl shadow p-6">
          <h2 className="text-xl font-semibold mb-2">Firebase initialization error</h2>
          <p className="mb-3 text-sm text-gray-700 dark:text-gray-200">{String(firebaseError.message || firebaseError)}</p>
          <p className="text-sm text-gray-600 dark:text-gray-300 mb-3">Common fixes:</p>
          <ul className="list-disc ml-5 text-sm text-gray-600 dark:text-gray-300">
            <li>Make sure you've pasted your Firebase config in the <code>firebaseConfig</code> object at the top of this file.</li>
            <li>If you're building a React Native app, don't use the web SDK — use <code>react-native-firebase</code> (separate native setup required).</li>
            <li>Ensure that Email/Password auth and Firestore are enabled in the Firebase console for your project.</li>
          </ul>
        </div>
      </div>
    );
  }

  if (loadingAuth) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <p>Checking authentication...</p>
      </div>
    );
  }

  return (
    <div className="min-h-screen p-6 bg-gray-50 dark:bg-gray-900 transition-colors">
      <header className="max-w-4xl mx-auto flex items-center justify-between mb-6">
        <motion.h1
          initial={{ x: -20, opacity: 0 }}
          animate={{ x: 0, opacity: 1 }}
          className="text-2xl font-bold text-gray-900 dark:text-gray-100"
        >
          Goal Tracker
        </motion.h1>

        <div className="flex items-center gap-3">
          <button
            onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}
            className="px-3 py-1 rounded-2xl border"
            aria-label="Toggle theme"
          >
            {theme === "light" ? "🌞 Light" : "🌙 Dark"}
          </button>

          {user ? (
            <div className="flex items-center gap-2">
              <span className="text-sm text-gray-700 dark:text-gray-200">{user.email}</span>
              <button onClick={handleLogout} className="px-3 py-1 rounded-2xl border">Logout</button>
            </div>
          ) : null}
        </div>
      </header>

      <main className="max-w-4xl mx-auto grid gap-6">
        {/* Auth card */}
        {!user ? (
          <motion.section
            initial={{ opacity: 0, y: 10 }}
            animate={{ opacity: 1, y: 0 }}
            className="p-6 bg-white dark:bg-gray-800 rounded-2xl shadow"
          >
            <h2 className="text-lg font-semibold mb-3 text-gray-900 dark:text-gray-100">Sign up / Login</h2>
            <div className="grid sm:grid-cols-3 gap-3">
              <input
                className="p-2 rounded border col-span-2"
                placeholder="Email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
              />
              <input
                className="p-2 rounded border col-span-2"
                placeholder="Password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
              />

              <div className="flex gap-2 items-center">
                <button onClick={handleSignup} className="px-4 py-2 rounded-2xl border">Sign up</button>
                <button onClick={handleLogin} className="px-4 py-2 rounded-2xl border">Login</button>
              </div>

              <p className="text-sm text-gray-600 dark:text-gray-300">Quick demo: use any email + password to create an account.</p>
            </div>
          </motion.section>
        ) : null}

        {/* Add goal card (visible only when logged in) */}
        {user ? (
          <motion.section
            initial={{ opacity: 0, y: 6 }}
            animate={{ opacity: 1, y: 0 }}
            className="p-6 bg-white dark:bg-gray-800 rounded-2xl shadow"
          >
            <h3 className="text-lg font-semibold mb-3 text-gray-900 dark:text-gray-100">Add a new goal</h3>
            <div className="grid sm:grid-cols-3 gap-3">
              <input
                placeholder="Goal name (e.g., Read pages)"
                value={goalName}
                onChange={(e) => setGoalName(e.target.value)}
                className="p-2 rounded border col-span-2"
              />
              <input
                placeholder="Target (number)"
                value={target}
                onChange={(e) => setTarget(e.target.value)}
                type="number"
                className="p-2 rounded border col-span-1"
              />
              <div className="flex gap-2">
                <button onClick={addGoal} className="px-4 py-2 rounded-2xl border">Add Goal</button>
                <button
                  onClick={() => {
                    setGoalName("");
                    setTarget("");
                  }}
                  className="px-4 py-2 rounded-2xl border"
                >
                  Reset
                </button>
              </div>
            </div>
          </motion.section>
        ) : null}

        {/* Goals list */}
        <section className="grid gap-3">
          {user ? (
            goals.length ? (
              goals.map((g) => (
                <motion.article
                  key={g.id}
                  initial={{ opacity: 0, y: 6 }}
                  animate={{ opacity: 1, y: 0 }}
                  className="p-4 bg-white dark:bg-gray-800 rounded-2xl shadow flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3"
                >
                  <div>
                    <h4 className="text-md font-semibold text-gray-900 dark:text-gray-100">{g.name}</h4>
                    <p className="text-sm text-gray-600 dark:text-gray-300">{g.progress} / {g.target} — {pct(g)}%</p>
                    <div className="mt-2 h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div style={{ width: `${pct(g)}%` }} className="h-full bg-gradient-to-r from-green-400 to-blue-500" />
                    </div>
                  </div>

                  <div className="flex gap-2">
                    <button onClick={() => updateProgress(g.id, 1)} className="px-3 py-1 rounded-2xl border">+1</button>
                    <button onClick={() => updateProgress(g.id, 5)} className="px-3 py-1 rounded-2xl border">+5</button>
                    <button onClick={() => updateProgress(g.id, 10)} className="px-3 py-1 rounded-2xl border">+10</button>
                    <button onClick={() => deleteGoal(g.id)} className="px-3 py-1 rounded-2xl border text-red-600">Delete</button>
                  </div>
                </motion.article>
              ))
            ) : (
              <div className="p-6 bg-white dark:bg-gray-800 rounded-2xl shadow text-center text-gray-600 dark:text-gray-300">
                No goals yet — add your first goal.
              </div>
            )
          ) : (
            <div className="p-6 bg-white dark:bg-gray-800 rounded-2xl shadow text-center text-gray-600 dark:text-gray-300">
              Log in to create and track goals. Your goals are saved privately to your account.
            </div>
          )}
        </section>

        {/* small footer */}
        <footer className="text-sm text-center text-gray-500 dark:text-gray-400 mt-6">
          <p>Animations: Framer Motion • Auth + Storage: Firebase Auth & Firestore</p>
        </footer>
      </main>
    </div>
  );
}
