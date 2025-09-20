PREREQUISITE
==============================
🔹 1. HTTPS Required: Sabse pehle aapki website ko HTTPS pe serve hona chahiye (PWA ke liye mandatory hai).
🔹 2. Manifest File (manifest.json): Aapko ek manifest.json banana hoga aur usko <head> tag me link karna hoga.
      public/manifest.json Example:

    {
      "name": "The Global Trip",
      "short_name": "TGT",
      "start_url": "/",
      "display": "standalone",
      "background_color": "#ffffff",
      "theme_color": "#007bff",
      "icons": [
        {
          "src": "/icons/icon-192x192.png",
          "sizes": "192x192",
          "type": "image/png"
        },
        {
          "src": "/icons/icon-512x512.png",
          "sizes": "512x512",
          "type": "image/png"
        }
      ]
    }

  NOTE: Aur isko HTML me link kijiye:
  
    <link rel="manifest" href="/manifest.json">
    <meta name="theme-color" content="#007bff">

🔹 3. Service Worker: Service worker aapke PWA ko offline aur caching support deta hai.
      public/service-worker.js
      
      const CACHE_NAME = "tgt-cache-v1";
      const urlsToCache = [
        "/",
        "/index.html",
        "/css/style.css",
        "/js/app.js",
        "/icons/icon-192x192.png",
        "/icons/icon-512x512.png"
      ];
      
      self.addEventListener("install", event => {
        event.waitUntil(
          caches.open(CACHE_NAME).then(cache => cache.addAll(urlsToCache))
        );
      });
      
      self.addEventListener("fetch", event => {
        event.respondWith(
          caches.match(event.request).then(response => {
            return response || fetch(event.request);
          })
        );
      });

  NOTE: Aur isko register karna hoga app.js me:
  
    if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("/service-worker.js")
        .then(() => console.log("Service Worker registered"))
        .catch(err => console.log("SW registration failed:", err));
    }

🔹 4. Icons: App install hone ke baad ek icon dikhata hai, iske liye aapko kam se kam 192x192 aur 512x512 size ke icons dene honge. (public/)
🔹 5. Testing: Chrome me Lighthouse tool (DevTools > Audits > PWA) se check kar sakte ho ki sab sahi kaam kar raha hai ya nahi. Mobile pe open karoge to “Add to Home Screen” option aayega.
🔹 6. Install Option User Ko Kaise Dikhaye?

      1. beforeinstallprompt Event
         Browser ek event fire karta hai: beforeinstallprompt.
         Aap usko listen karke apne UI me "Install App" button dikha sakte ho.
         Example (Vue ya Vanilla JS dono me chal jayega):

         let deferredPrompt;

          window.addEventListener("beforeinstallprompt", (e) => {
            // Default prompt ko rok do
            e.preventDefault();
            deferredPrompt = e;
          
            // Apna custom install button dikhao
            const installBtn = document.getElementById("installAppBtn");
            installBtn.style.display = "block";
          
            installBtn.addEventListener("click", async () => {
              installBtn.style.display = "none"; // button hide
              deferredPrompt.prompt(); // native install prompt open karega
          
              const { outcome } = await deferredPrompt.userChoice;
              console.log(`User response: ${outcome}`);
              deferredPrompt = null;
            });
          });

       2. HTML me button rakho: Aap apne layout me kahin bhi ek button rakho:

          <button id="installAppBtn" style="display:none; padding:10px 20px; background:#007bff; color:white; border:none; border-radius:6px; cursor:pointer;">
            📲 Install Our App
          </button>
          
       Default me ye button hidden hoga. Jab browser installable condition detect karega (beforeinstallprompt fire hoga), tab ye button visible hoga.
      
       3. UX Best Practice
          Button ko homepage ya navbar me dikhana best hota hai (jaise “Install App”).
          Aap user ko ek popup modal bhi dikha sakte ho jisme install button ho.
          Desktop browsers me bhi ye kaam karega (user ko Chrome/Edge me install prompt milega).

BUTTON INTEGRATION WITH VUE, INERTIA AND LARAVEL WEBSITE
=========================================================

Inside Template Block

    <!-- Install Button -->
    <button
      v-show="canInstall"
      @click="installApp"
      class="px-4 py-2 bg-blue-600 text-white rounded-lg"
    >
      📲 Install App
    </button>

Inside Script Block

    import { ref, onMounted } from "vue";
  
    const canInstall = ref(false);
    let deferredPrompt = null;
    
    const installApp = async () => {
      if (!deferredPrompt) return;
      deferredPrompt.prompt();
      const { outcome } = await deferredPrompt.userChoice;
      console.log("User response:", outcome);
      deferredPrompt = null;
      canInstall.value = false;
    };
    
    onMounted(() => {
      window.addEventListener("beforeinstallprompt", (e) => {
        e.preventDefault();
        deferredPrompt = e;
        canInstall.value = true; // button show
      });
    });

🔹 iOS case

iOS Safari beforeinstallprompt support nahi karta, waha button kabhi nahi dikhega.
Aap alag se detect karke (user-agent se) ek tooltip ya modal dikha sakte ho:
"Tap Share → Add to Home Screen"
