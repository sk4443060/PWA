First of all configure your web app to PWA (see PWA.md) and after that follow this reusable component

resources/js/composables/usePWAInstall.js

    import { ref, onMounted } from "vue";

    const deferredPrompt = ref(null);
    const isInstalled = ref(false);
    
    export function usePWAInstall() {
      const isiOS = () =>
        /iphone|ipad|ipod/.test(window.navigator.userAgent.toLowerCase());
    
      const installApp = async () => {
        if (deferredPrompt.value) {
          // Native install flow
          deferredPrompt.value.prompt();
          const { outcome } = await deferredPrompt.value.userChoice;
          console.log("User response:", outcome);
          deferredPrompt.value = null;
        } else {
          // Fallback manual guide
          if (isiOS()) {
            alert("📲 Tap Share → Add to Home Screen");
          } else {
            alert("📲 Open browser menu → Add to Home Screen");
          }
        }
      };
    
      onMounted(() => {
        // Detect install prompt
        window.addEventListener("beforeinstallprompt", (e) => {
          e.preventDefault();
          deferredPrompt.value = e;
        });
    
        // Detect if already installed
        window.addEventListener("appinstalled", () => {
          console.log("App installed");
          isInstalled.value = true;
        });
      });
    
      return {
        installApp,
        isInstalled,
      };
    }

resources/js/Components/PWAInstallButton.vue

    <template>
      <button
        @click="installApp"
        class="px-4 py-2 bg-blue-600 text-white rounded-lg"
      >
        📲 Install App
      </button>
    </template>
    
    <script setup>
    import { usePWAInstall } from "../composables/usePWAInstall";
    
    const { installApp } = usePWAInstall();
    </script>

✅ Behavior

- Button hamesha dikhega (app installed ho ya na ho).
- Agar browser allow kare to native install prompt open hoga.
- Agar event available na ho (ya app already installed ho) to manual instructions (alert ya modal) dikh jayengi.

📱 iOS (Safari)

- Reality: iOS Safari beforeinstallprompt support hi nahi karta.
- Behavior in code:
  - Button hamesha dikhai dega.
  - Jab user button click karega → deferredPrompt null hoga → fallback chalega.
  - Fallback me alert aayega:
 
        📲 Tap Share → Add to Home Screen
    
  - ✅ User ko sahi manual step milega (kyunki wahi iOS me kaam karta hai).
 
🤖 Android (Chrome / Edge)

- Case 1: Jab browser installable condition detect karega (HTTPS + manifest.json + service worker + kuch user visits)
  -  beforeinstallprompt event trigger hoga.
  -  Code me deferredPrompt set ho jayega.
  -  Jab user button click karega → native install popup khulega.
  -  Agar user install kar leta hai → appinstalled event trigger hoga, aur console me "App installed" print hoga.
 
- Case 2: Jab beforeinstallprompt trigger nahi hua (jaise: already installed ho ya browser ne condition fulfill nahi samjha)
  -  deferredPrompt null hoga.
  -  User jab button click karega → fallback manual guide alert dikhega:
 
          📲 Open browser menu → Add to Home Screen
     
  -  ✅ Iska matlab: Button hamesha rahega →
      -  Kabhi native install prompt chalega
      -  Kabhi fallback manual guide chalega
   
🔎 Summary

- iOS: Hamesha fallback (manual steps).
- Android:
  -  Agar possible hai → native install popup.
  -  Agar nahi hai (ya app already installed hai) → manual steps.
