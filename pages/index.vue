<template>
  <div class="ninja-page">
    <header class="ninja-nav-wrap">
      <nav class="ninja-nav">
        <NuxtLink to="/" class="ninja-brand"><img src="@/assets/img/logo-light-white.png" alt="Erranders" /></NuxtLink>
        <div class="ninja-nav-links">
          <a href="#benefits">Benefits</a>
          <a href="#how">How it works</a>
          <a href="#earnings">Earnings</a>
        </div>
        <div class="ninja-nav-actions">
          <template v-if="isLoggedIn">
            <div class="ninja-nav-user">
              <span class="ninja-nav-avatar">{{ riderInitial }}</span>
              <span class="ninja-nav-user-copy"><strong>{{ riderName }}</strong><small>Signed in</small></span>
            </div>
            <NuxtLink to="/dashboard" class="ninja-nav-cta">Dashboard <ArrowRight class="h-4 w-4" /></NuxtLink>
          </template>
          <template v-else>
            <NuxtLink to="/auth/login" class="ninja-nav-login">Log in</NuxtLink>
            <NuxtLink to="/auth/register" class="ninja-nav-cta">Join as Ninja <ArrowRight class="h-4 w-4" /></NuxtLink>
          </template>
          <button type="button" class="ninja-burger" aria-label="Open menu" @click="mobileNav = !mobileNav"><MenuIcon class="h-5 w-5" /></button>
        </div>
      </nav>
      <Teleport to="body">
        <Transition name="nm-fade">
          <div v-if="mobileNav" class="nm-shell">
            <div class="nm-glow nm-glow-a" aria-hidden="true" /><div class="nm-glow nm-glow-b" aria-hidden="true" />
            <header class="nm-top">
              <NuxtLink to="/" class="nm-logo" @click="mobileNav = false"><img src="@/assets/img/logo-light-white.png" alt="Erranders" /></NuxtLink>
              <button type="button" class="nm-close" aria-label="Close menu" @click="mobileNav = false"><X class="h-5 w-5" /></button>
            </header>

            <div v-if="isLoggedIn" class="nm-user">
              <span class="nm-avatar">{{ riderInitial }}</span>
              <div><small>SIGNED IN AS NINJA</small><h2>{{ riderName }}</h2><p>{{ user?.email }}</p></div>
            </div>
            <div v-else class="nm-guest">
              <span class="nm-kicker">RIDER ACCESS</span>
              <h2>Turn campus walks<br />into <em>cash.</em></h2>
              <p>Join the Errand Ninja network or sign in to continue your runs.</p>
              <div><NuxtLink to="/auth/register" class="nm-primary" @click="mobileNav = false">Create rider account <ArrowRight class="h-4 w-4" /></NuxtLink><NuxtLink to="/auth/login" class="nm-secondary" @click="mobileNav = false">Log in</NuxtLink></div>
            </div>

            <NuxtLink v-if="isLoggedIn" to="/dashboard" class="nm-dashboard" @click="mobileNav = false">Open Ninja Dashboard <ArrowRight class="h-4 w-4" /></NuxtLink>

            <nav class="nm-links">
              <p>EXPLORE</p>
              <a href="#benefits" @click="mobileNav = false"><span><Zap class="h-4 w-4" /> Benefits</span><ChevronRight class="h-4 w-4" /></a>
              <a href="#how" @click="mobileNav = false"><span><Bike class="h-4 w-4" /> How it works</span><ChevronRight class="h-4 w-4" /></a>
              <a href="#earnings" @click="mobileNav = false"><span><Banknote class="h-4 w-4" /> Earnings</span><ChevronRight class="h-4 w-4" /></a>
            </nav>

            <div v-if="isLoggedIn" class="nm-quick">
              <NuxtLink to="/earnings" @click="mobileNav = false"><Wallet class="h-4 w-4" /> Earnings</NuxtLink>
              <NuxtLink to="/deliveries" @click="mobileNav = false"><Package class="h-4 w-4" /> Deliveries</NuxtLink>
              <NuxtLink to="/notifications" @click="mobileNav = false"><Bell class="h-4 w-4" /> Alerts</NuxtLink>
              <NuxtLink to="/profile" @click="mobileNav = false"><User class="h-4 w-4" /> Profile</NuxtLink>
            </div>

            <footer class="nm-footer">
              <p><span /> Active Campus Ninja</p>
              <button v-if="isLoggedIn" type="button" @click="logoutRider"><LogOut class="h-4 w-4" /> Log out</button>
              <NuxtLink v-else to="/auth/login" @click="mobileNav = false">Already a Ninja? <ArrowRight class="h-4 w-4" /></NuxtLink>
            </footer>
          </div>
        </Transition>
      </Teleport>
    </header>

    <main>
      <section class="ninja-hero">
        <div class="ninja-dots" aria-hidden="true" />
        <div class="ninja-hero-inner">
          <div class="ninja-hero-copy">
            <h1>Erranders for<br />Campus<br /><em>Ninjas.</em></h1>
            <h2>Pick up from any campus vendor</h2>
            <p>Why trek across campus empty-handed? Deliver food packages and urgent items for students along your normal path. Flexible schedule, zero boss, and instant 24/7 bank payouts.</p>
            <div class="ninja-hero-actions">
              <NuxtLink :to="isLoggedIn ? '/dashboard' : '/auth/register'" class="ninja-btn is-orange">{{ isLoggedIn ? 'Enter Ninja Dashboard' : 'Join the Fleet' }} <ArrowRight class="h-4 w-4" /></NuxtLink>
              <a href="#how" class="ninja-btn is-dark">How Ninja Hustle Works <ArrowRight class="h-4 w-4" /></a>
            </div>
            <ul class="ninja-checks">
              <li><CheckCircle2 /> Walk, skate, or ride</li>
              <li><CheckCircle2 /> 100% Student tips are yours</li>
              <li><CheckCircle2 /> Instant 24/7 bank cashouts</li>
            </ul>
          </div>

          <div class="ninja-hero-art" aria-label="Campus Ninja illustration">
            <div class="ninja-blob"><img src="/img/campus_ninja_delivery.jpg" alt="A Campus Errand Ninja delivering an order" /></div>
            <div class="ninja-credit"><div class="ninja-credit-head"><div><small>ERRANDERS</small><b>Credit alert</b></div><i>NOW</i></div><strong>+₦1,500</strong></div>
            <div class="ninja-daily"><strong>₦12k – ₦25k Daily</strong><span>Work Between Classes</span><b><CheckCircle2 /> Instant Bank Alert</b></div>
            <div class="ninja-active"><span /> <Bike class="h-4 w-4" /> Active Campus Ninja</div>
          </div>
        </div>

        <div class="ninja-marquee is-dark"><div><span>Flexible Hours</span><b>✦</b><span>Work Between Classes</span><b>✦</b><span>Safe Campus Deliveries</span><b>✦</b><span>Instant Withdrawals</span><b>✦</b><span>Flexible Hours</span></div></div>
        <div class="ninja-marquee is-orange"><div><span>Zero Commission</span><b>✦</b><span>Flexible Hours</span><b>✦</b><span>Work Between Classes</span><b>✦</b><span>Safe Campus Deliveries</span><b>✦</b><span>Instant Withdrawals</span></div></div>

        <div class="ninja-trust">
          <div><span class="ninja-trust-icon"><Banknote /></span><p><b>₦10k – ₦25k+ Daily</b><small>Real Campus Hustle</small></p></div>
          <div><span class="ninja-trust-icon"><TrendingUp /></span><p><b>Custom Errands</b><small>Bargain price on your terms</small></p></div>
          <div><span class="ninja-trust-icon"><Footprints /></span><p><b>No Bike Needed</b><small>Walk &amp; deliver between halls</small></p></div>
          <div><span class="ninja-trust-icon"><Zap /></span><p><b>Instant Cashout</b><small>To any Nigerian bank 24/7</small></p></div>
        </div>
      </section>

      <section id="how" class="ninja-how">
        <div class="ninja-kicker">HOW NINJA HUSTLE WORKS</div>
        <h2>Three taps. <em>Paid.</em></h2>
        <div class="ninja-steps">
          <article>
            <div class="ninja-step-head"><span>1</span><h3>Go online</h3></div>
            <p>Toggle your status whenever you are free between classes.</p>
            <div class="ninja-online"><b>You are online</b><i><span /></i></div>
          </article>
          <article>
            <div class="ninja-step-head"><span>2</span><h3>Take a run</h3></div>
            <p>Pick up from any campus vendor, or take a custom errand.</p>
            <div class="ninja-run-tags"><b>Campus vendor</b><span>Custom errand</span></div>
            <small>Bargain your price</small>
          </article>
          <article>
            <div class="ninja-step-head"><span>3</span><h3>Cash out</h3></div>
            <p>Withdraw instantly to any Nigerian bank. Student tips are 100% yours.</p>
            <div class="ninja-cash"><div><small>CREDIT ALERT</small><i>24/7</i></div><strong>+₦1,500</strong><span>Straight to your bank</span></div>
          </article>
        </div>
      </section>

      <section id="benefits" class="ninja-toolkit">
        <div class="ninja-toolkit-pill"><Zap class="h-4 w-4" /> The Rider Toolkit</div>
        <h2>Everything you need<br />to <em>earn on the go.</em></h2>
        <p class="ninja-toolkit-lead">We built Erranders to fit perfectly into your student life. Work when you want, how you want, wherever you are.</p>
        <div class="ninja-tool-grid">
          <article class="is-flex">
            <span class="ninja-tool-icon is-amber"><Clock /></span>
            <h3>Ultra–Flexible Hours</h3>
            <p>No shifts, no bosses. Turn on the app between classes to accept deliveries and turn it off when you need to study.</p>
            <div class="ninja-toggle-row"><b>Online. Accepting runs</b><i class="is-on"><span /></i></div>
            <div class="ninja-toggle-row is-off"><b>Offline. Time to study</b><i><span /></i></div>
          </article>
          <article class="is-dark">
            <span class="ninja-tool-icon is-dark"><Banknote /></span>
            <h3>Instant Withdrawals</h3>
            <p>Get paid for every delivery instantly. Withdraw your earnings straight to your bank account with zero waiting period.</p>
            <div class="ninja-withdraw">
              <div class="ninja-credit-mini"><div><small>CREDIT ALERT</small><i>JUST NOW</i></div><strong>+₦1,500</strong></div>
              <div class="ninja-withdraw-btn"><Banknote /><p><b>Withdraw</b><small>Zero waiting period</small></p></div>
            </div>
          </article>
          <article class="is-peach">
            <span class="ninja-tool-icon is-peach"><Footprints /></span>
            <h3>Zero Vehicle Required</h3>
            <p>Most deliveries are within campus boundaries. Walk, skate, or cycle. Deliver food using the method that suits your rhythm.</p>
            <div class="ninja-modes"><span>🚶 Walk</span><span>🛹 Skate</span><span>🚲 Cycle</span></div>
          </article>
          <article class="is-safe">
            <span class="ninja-tool-icon is-mint"><ShieldCheck /></span>
            <h3>Protected &amp; Safe</h3>
            <p>Only authorized students are part of our ecosystem, making deliveries safe and trustworthy across the campus.</p>
            <span class="ninja-safe-pill"><ShieldCheck /> Authorized students only</span>
          </article>
        </div>
      </section>

      <section id="earnings" class="ninja-love">
        <h2>Loved by <em>student riders.</em></h2>
        <p>Hear from students who are funding their campus life with Erranders.</p>
        <div class="ninja-testimonials">
          <article class="is-feature">
            <strong>15k</strong><small>EXTRA, EVERY WEEK</small>
            <p>“I make an extra 15k every week just by delivering food on my way back to the hostel from evening classes.”</p>
            <div class="ninja-person"><span>D</span><p><b>Daniel</b><small>400L ENGINEERING</small></p></div>
          </article>
          <article><Quote class="h-7 w-7" /><p>“The instant withdrawal is the real deal. I can easily sort out my data subscriptions and handouts without calling home.”</p><div class="ninja-person"><span>T</span><p><b>Tobi</b><small>200L Mass Comm</small></p></div></article>
          <article><Quote class="h-7 w-7" /><p>“It fits perfectly with my schedule. I just toggle my status to online whenever I am free and want to make quick cash.”</p><div class="ninja-person"><span>C</span><p><b>Chidera</b><small>300L Accounting</small></p></div></article>
          <article class="is-wide"><Quote class="h-7 w-7" /><p>“Very safe because I am only delivering to my fellow students inside the campus. Plus, I don't even need a bike to start.”</p><div class="ninja-person"><span>F</span><p><b>Fatima</b><small>100L BioChem</small></p></div></article>
        </div>
      </section>

      <section class="ninja-cta-wrap">
        <div class="ninja-cta">
          <span class="ninja-cta-watermark">Start Earning</span>
          <h2>Ready to turn your<br /><em>commute into cash?</em></h2>
          <p>Join thousands of successful student riders on Erranders today.</p>
          <NuxtLink :to="isLoggedIn ? '/dashboard' : '/auth/register'" class="ninja-btn is-orange">{{ isLoggedIn ? 'Open Ninja Dashboard' : 'Join the Fleet' }} <ArrowRight class="h-4 w-4" /></NuxtLink>
        </div>
      </section>
    </main>

    <footer class="ninja-footer">
      <div class="ninja-footer-main">
        <div><div class="ninja-footer-brand"><span>🛍</span><b>Erranders Riders</b></div><p>Join thousands of students earning extra cash simply by walking to class.</p></div>
        <div><small>PLATFORM</small><a href="#benefits">About Us</a><a href="#how">Rider Support</a><a href="#earnings">FAQ</a></div>
        <div><small>LEGAL</small><a href="/terms">Rider Agreement</a><a href="/privacy">Privacy Policy</a></div>
        <div><small>ERRANDERS NETWORK</small><a href="https://www.erranders.org/vendors">🍴 Order Food</a><a href="https://vendor.erranders.org/auth/register">🏪 Open a Store</a></div>
      </div>
      <div class="ninja-footer-bottom"><b>Erranders is a product of Erranders Company Limited.</b><span>© 2026 Erranders Company Limited. All rights reserved.</span></div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { ArrowRight, CheckCircle2, Bike, Quote, Zap, Banknote, TrendingUp, Footprints, Clock, ShieldCheck, Menu as MenuIcon, X, ChevronRight, Wallet, Package, Bell, User, LogOut } from 'lucide-vue-next'
import { useUser } from '@/composables/modules/auth/user'

definePageMeta({ layout: false })
const { isLoggedIn, user, logOut } = useUser()
const mobileNav = ref(false)
const riderName = computed(() => `${user.value?.firstName || ''} ${user.value?.lastName || ''}`.trim() || user.value?.email || 'Campus Ninja')
const riderInitial = computed(() => (user.value?.firstName?.[0] || user.value?.email?.[0] || 'N').toUpperCase())
const logoutRider = () => { mobileNav.value = false; logOut(); navigateTo('/') }

useHead({
  title: 'Errand Ninja by Erranders | Turn Campus Walks into Cash',
  meta: [{ name: 'description', content: 'Earn ₦10,000 - ₦25,000 daily delivering food and running errands for fellow students. Ultra-flexible, safe, and instant daily bank withdrawals.' }],
})
</script>

<style scoped>
.ninja-page { min-height: 100vh; background: #fdfcf9; color: #15100c; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif; overflow: hidden; }
.ninja-nav-wrap { position: relative; z-index: 40; padding: 24px 24px 0; }
.ninja-nav { display: flex; align-items: center; gap: 40px; max-width: 1320px; margin: 0 auto; border-radius: 999px; background: #15100c; padding: 11px 14px 11px 28px; box-shadow: 0 10px 25px rgba(21,16,12,.12); }
.ninja-brand img { display: block; width: 135px; height: auto; }
.ninja-nav-links { display: flex; align-items: center; gap: 34px; margin-left: 90px; }
.ninja-nav-links a { color: #f5f1ea; font-size: 12px; font-weight: 700; text-decoration: none; }
.ninja-nav-links a:hover { color: #f26a2e; }
.ninja-nav-actions { display: flex; align-items: center; gap: 10px; margin-left: auto; }
.ninja-nav-user { display: flex; align-items: center; gap: 9px; color: #fff; min-width: 0; }
.ninja-nav-avatar { display: grid; place-items: center; width: 32px; height: 32px; flex: 0 0 32px; border-radius: 999px; background: #5b2a17; color: #f26a2e; font-size: 12px; font-weight: 900; }
.ninja-nav-user-copy { display: flex; flex-direction: column; min-width: 0; max-width: 150px; line-height: 1.15; }
.ninja-nav-user-copy strong { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: 11px; font-weight: 800; }
.ninja-nav-user-copy small { margin-top: 2px; color: #a99e93; font-size: 8px; font-weight: 700; text-transform: uppercase; letter-spacing: .06em; }
.ninja-nav-login { display: inline-flex; align-items: center; justify-content: center; border: 1px solid rgba(255,255,255,.25); border-radius: 999px; padding: 10px 16px; color: #fff; font-size: 11px; font-weight: 800; text-decoration: none; transition: border-color .15s ease, color .15s ease; }
.ninja-nav-login:hover { border-color: #f26a2e; color: #f26a2e; }
.ninja-nav-cta { display: inline-flex; align-items: center; gap: 9px; border: 2px solid #f26a2e; border-radius: 999px; background: #f26a2e; padding: 11px 19px; color: #15100c; font-size: 12px; font-weight: 900; text-decoration: none; }
.ninja-burger { display: none; place-items: center; width: 40px; height: 40px; border: 1px solid rgba(255,255,255,.2); border-radius: 999px; background: transparent; color: #fff; }
.ninja-mobile-nav { display: none; }

.ninja-hero { position: relative; padding: 50px 24px 0; background-image: radial-gradient(#dcd5ca 1px, transparent 1px); background-size: 21px 21px; }
.ninja-hero-inner { display: grid; grid-template-columns: 1.03fr .97fr; align-items: center; max-width: 1320px; margin: 0 auto; min-height: 660px; }
.ninja-hero-copy { max-width: 650px; }
.ninja-hero h1 { margin: 0; font-size: clamp(64px, 7.8vw, 105px); font-weight: 900; line-height: .84; letter-spacing: -.075em; }
.ninja-hero h1 em { display: block; color: #f26a2e; font-family: Georgia, "Times New Roman", serif; font-weight: 500; font-style: italic; letter-spacing: -.065em; }
.ninja-hero h2 { margin: 23px 0 0; color: #a94318; font-size: 21px; font-weight: 900; letter-spacing: -.025em; }
.ninja-hero-copy > p { max-width: 560px; margin: 13px 0 0; color: #514b45; font-size: 14px; line-height: 1.62; }
.ninja-hero-actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 23px; }
.ninja-btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; border-radius: 999px; padding: 14px 20px; font-size: 11px; font-weight: 900; text-decoration: none; }
.ninja-btn.is-orange { background: #f26a2e; color: #fff; }
.ninja-btn.is-orange:hover { background: #d8561f; }
.ninja-btn.is-dark { background: #15100c; color: #fff; }
.ninja-btn.is-dark:hover { background: #2b211b; }
.ninja-checks { display: flex; flex-wrap: wrap; gap: 9px 25px; margin: 25px 0 0; padding: 0; list-style: none; color: #5b564f; font-size: 10px; font-weight: 600; }
.ninja-checks li { display: inline-flex; align-items: center; gap: 5px; }
.ninja-checks svg { width: 14px; color: #3b9660; }
.ninja-hero-art { position: relative; min-height: 490px; }
.ninja-blob { position: absolute; inset: 10% 2% 4% 14%; overflow: hidden; border: 10px solid #f26a2e; border-radius: 42% 58% 48% 52% / 45% 38% 62% 55%; background: #f6eee3; transform: rotate(7deg); box-shadow: 0 24px 50px rgba(67,42,24,.18); }
.ninja-blob img { width: 100%; height: 100%; object-fit: cover; object-position: 27% 27%; transform: rotate(-7deg) scale(1.04); }
.ninja-blob::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, rgba(242,106,46,.02), rgba(31,19,10,.18)); pointer-events: none; }
.ninja-credit { position: absolute; top: 7%; right: 2%; width: 245px; border-radius: 12px; background: #15100c; padding: 16px 19px; color: #fff; box-shadow: 0 15px 25px rgba(0,0,0,.18); }
.ninja-credit-head { display: flex; justify-content: space-between; align-items: flex-start; }
.ninja-credit small { display: block; color: #b7a99a; font-size: 8px; font-weight: 900; letter-spacing: .08em; }
.ninja-credit i { color: #9b8f82; font-size: 7px; font-style: normal; }
.ninja-credit b { display: block; margin-top: 5px; font-size: 13px; }
.ninja-credit strong { display: block; margin-top: 3px; color: #35d366; font-size: 28px; letter-spacing: -.04em; }
.ninja-daily { position: absolute; top: 44%; left: 0; width: 194px; border: 1px solid #e3dbd0; border-radius: 13px; background: #fffdf9; padding: 13px 15px; box-shadow: 0 12px 25px rgba(50,38,25,.1); }
.ninja-daily strong { display: block; font-size: 17px; letter-spacing: -.03em; }
.ninja-daily span { display: block; margin-top: 1px; color: #756b61; font-size: 9px; }
.ninja-daily b { display: flex; align-items: center; gap: 4px; margin-top: 8px; color: #299354; font-size: 9px; }
.ninja-daily svg { width: 12px; }
.ninja-active { position: absolute; right: 9%; bottom: 11%; display: flex; align-items: center; gap: 5px; border-radius: 999px; background: #fff; padding: 8px 11px; color: #15100c; font-size: 9px; font-weight: 800; box-shadow: 0 8px 18px rgba(0,0,0,.1); }
.ninja-active > span { width: 6px; height: 6px; border-radius: 999px; background: #29ad5b; }

.ninja-marquee { position: relative; z-index: 2; width: calc(100% + 60px); margin-left: -30px; overflow: hidden; white-space: nowrap; }
.ninja-marquee.is-dark { transform: rotate(-1.5deg); background: #15100c; color: #fff; padding: 10px 0; }
.ninja-marquee.is-orange { transform: rotate(-1.5deg); margin-top: -3px; background: #f26a2e; color: #15100c; padding: 10px 0; }
.ninja-marquee div { display: flex; align-items: center; justify-content: center; gap: 31px; width: max-content; margin: 0 auto; padding: 0 30px; }
.ninja-marquee span { font-size: 19px; font-weight: 900; letter-spacing: -.04em; }
.ninja-marquee b { font-size: 18px; color: #f26a2e; }
.ninja-marquee.is-orange b { color: #fff; }

.ninja-trust { position: relative; z-index: 3; display: grid; grid-template-columns: repeat(4, 1fr); gap: 0; max-width: 1320px; margin: 40px auto 45px; border-radius: 19px; background: #15100c; padding: 22px 26px; color: #fff; }
.ninja-trust > div { display: flex; align-items: center; gap: 13px; padding: 0 18px; border-right: 1px solid rgba(255,255,255,.14); }
.ninja-trust > div:last-child { border: 0; }
.ninja-trust-icon { display: grid; place-items: center; width: 37px; height: 37px; border-radius: 10px; background: #5b2a17; color: #f26a2e; }
.ninja-trust-icon svg { width: 17px; }
.ninja-trust p { margin: 0; }
.ninja-trust b { display: block; font-size: 11px; font-weight: 900; }
.ninja-trust small { display: block; margin-top: 2px; color: #a99e93; font-size: 8px; }

.ninja-how { padding: 72px 24px 70px; background: #fdfcf9; background-image: radial-gradient(#dcd5ca 1px, transparent 1px); background-size: 21px 21px; }
.ninja-kicker { color: #9f4920; text-align: center; font-size: 8px; font-weight: 900; letter-spacing: .17em; }
.ninja-how h2 { margin: 10px 0 36px; text-align: center; font-size: clamp(44px, 5.5vw, 76px); font-weight: 900; letter-spacing: -.07em; line-height: .9; }
.ninja-how h2 em { color: #f26a2e; font-family: Georgia, "Times New Roman", serif; font-weight: 500; font-style: italic; letter-spacing: -.06em; }
.ninja-steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; max-width: 1220px; margin: 0 auto; }
.ninja-steps article { display: flex; flex-direction: column; min-height: 260px; border: 1px solid #e4dbd0; border-radius: 20px; background: #fffdf9; padding: 29px; }
.ninja-step-head { display: flex; align-items: center; gap: 15px; }
.ninja-step-head span { display: grid; place-items: center; width: 43px; height: 43px; border-radius: 999px; background: #f26a2e; color: #fff; font-family: Georgia, serif; font-size: 24px; font-style: italic; }
.ninja-step-head h3 { margin: 0; font-size: 25px; font-weight: 900; letter-spacing: -.04em; }
.ninja-steps article > p { margin: 14px 0 0; color: #5c554e; font-size: 13px; line-height: 1.55; }
.ninja-online { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-top: auto; border-radius: 9px; background: #f7f0e7; padding: 12px 14px; font-size: 10px; }
.ninja-online i, .ninja-toggle-row i { display: flex; align-items: center; justify-content: flex-end; width: 36px; height: 19px; border-radius: 999px; background: #2fc267; padding: 2px; }
.ninja-online i span, .ninja-toggle-row i span { display: block; width: 15px; height: 15px; border-radius: 999px; background: #fff; }
.ninja-run-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: auto; }
.ninja-run-tags b, .ninja-run-tags span { border: 1px solid #15100c; border-radius: 999px; padding: 8px 13px; font-size: 9px; font-weight: 800; }
.ninja-run-tags b { background: #15100c; color: #fff; }
.ninja-steps article > small { margin-top: 7px; color: #b34d21; font-size: 9px; font-weight: 800; }
.ninja-cash { margin-top: auto; border-radius: 11px; background: #15100c; padding: 13px 15px; color: #fff; }
.ninja-cash div { display: flex; justify-content: space-between; color: #aca093; font-size: 7px; letter-spacing: .04em; }
.ninja-cash div small { font-weight: 800; }
.ninja-cash div i { font-style: normal; }
.ninja-cash strong { display: block; margin-top: 2px; color: #2dd267; font-size: 25px; letter-spacing: -.04em; }
.ninja-cash > span { color: #e6d9cd; font-size: 8px; }

.ninja-toolkit { padding: 65px 24px 70px; background: #fdfcf9; background-image: radial-gradient(#ddd7cd 1px, transparent 1px); background-size: 21px 21px; }
.ninja-toolkit-pill { display: flex; align-items: center; justify-content: center; gap: 5px; width: fit-content; margin: 0 auto 12px; border-radius: 999px; background: #e9faec; padding: 7px 12px; color: #237a43; font-size: 9px; font-weight: 800; }
.ninja-toolkit h2 { margin: 0; text-align: center; font-size: clamp(44px, 5.5vw, 76px); line-height: .9; font-weight: 900; letter-spacing: -.07em; }
.ninja-toolkit h2 em { color: #f26a2e; font-family: Georgia, serif; font-weight: 500; font-style: italic; letter-spacing: -.06em; }
.ninja-toolkit-lead { max-width: 590px; margin: 18px auto 32px; color: #615a53; text-align: center; font-size: 13px; line-height: 1.5; }
.ninja-tool-grid { display: grid; grid-template-columns: 1fr 1.65fr; gap: 16px; max-width: 1280px; margin: 0 auto; }
.ninja-tool-grid article { border: 1px solid #e4dbd0; border-radius: 20px; background: #fffdf9; padding: 28px; }
.ninja-tool-grid article.is-dark { background: #15100c; color: #fff; border-color: #15100c; }
.ninja-tool-grid article.is-peach { background: #fff4e9; }
.ninja-tool-icon { display: grid; place-items: center; width: 42px; height: 42px; margin-bottom: 19px; border-radius: 11px; background: #fff1df; color: #15100c; }
.ninja-tool-icon svg { width: 19px; }
.ninja-tool-icon.is-dark { background: #5d2d19; color: #f26a2e; }
.ninja-tool-icon.is-peach { background: #fffdf9; }
.ninja-tool-icon.is-mint { background: #e9faec; color: #2f8a4c; }
.ninja-tool-grid h3 { margin: 0; font-size: 27px; font-weight: 900; letter-spacing: -.05em; }
.ninja-tool-grid p { max-width: 520px; margin: 10px 0 0; color: #5e574f; font-size: 12px; line-height: 1.6; }
.ninja-tool-grid .is-dark p { color: #bbae9f; }
.ninja-tool-grid article.is-flex { grid-row: span 1; }
.ninja-tool-grid article.is-dark { grid-column: 2; grid-row: 1; }
.ninja-tool-grid article.is-peach { grid-column: 1; }
.ninja-tool-grid article.is-safe { grid-column: 2; }
.ninja-toggle-row { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-top: 19px; border-radius: 8px; padding: 10px 12px; background: #f7f0e7; font-size: 9px; }
.ninja-toggle-row.is-off { margin-top: 8px; background: #f3ede5; color: #8b8075; }
.ninja-toggle-row i { background: #ddd2c5; }
.ninja-toggle-row i.is-on { background: #2fc267; }
.ninja-withdraw { display: grid; grid-template-columns: 1.15fr .85fr; gap: 9px; margin-top: 36px; }
.ninja-credit-mini, .ninja-withdraw-btn { border: 1px solid rgba(255,255,255,.14); border-radius: 10px; background: #211a16; padding: 14px; }
.ninja-credit-mini div { display: flex; justify-content: space-between; color: #a39689; font-size: 7px; }
.ninja-credit-mini strong { display: block; color: #2ed36a; font-size: 24px; }
.ninja-withdraw-btn { display: flex; align-items: center; gap: 9px; }
.ninja-withdraw-btn svg { width: 22px; color: #f26a2e; }
.ninja-withdraw-btn p { margin: 0; }
.ninja-withdraw-btn b { display: block; font-size: 10px; }
.ninja-withdraw-btn small { display: block; margin-top: 2px; color: #a39689; font-size: 8px; }
.ninja-modes { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 20px; }
.ninja-modes span { border: 1px solid #e5d9cc; border-radius: 999px; background: #fffdf9; padding: 8px 12px; font-size: 10px; font-weight: 800; }
.ninja-safe-pill { display: inline-flex; align-items: center; gap: 5px; margin-top: 20px; border-radius: 999px; background: #e9faec; padding: 8px 11px; color: #237a43; font-size: 9px; font-weight: 800; }
.ninja-safe-pill svg { width: 14px; }

.ninja-love { padding: 60px 24px 68px; background: #fdfcf9; background-image: radial-gradient(#ddd7cd 1px, transparent 1px); background-size: 21px 21px; }
.ninja-love h2 { margin: 0; text-align: center; font-size: clamp(38px, 5vw, 69px); line-height: .95; font-weight: 900; letter-spacing: -.07em; }
.ninja-love h2 em { color: #f26a2e; font-family: Georgia, serif; font-weight: 500; font-style: italic; letter-spacing: -.06em; }
.ninja-love > p { margin: 11px 0 28px; text-align: center; color: #6d645c; font-size: 11px; }
.ninja-testimonials { display: grid; grid-template-columns: 1.2fr 1fr 1fr; gap: 16px; max-width: 1280px; margin: 0 auto; }
.ninja-testimonials article { border: 1px solid #e4dbd0; border-radius: 18px; background: #fffdf9; padding: 24px; }
.ninja-testimonials article > svg { color: #f26a2e; opacity: .55; }
.ninja-testimonials article > p { margin: 16px 0 25px; color: #19130f; font-size: 13px; font-weight: 700; line-height: 1.45; }
.ninja-testimonials article.is-feature { grid-row: span 2; display: flex; flex-direction: column; background: #f26a2e; color: #fff; border-color: #f26a2e; }
.ninja-testimonials article.is-feature > strong { font-family: Georgia, serif; font-size: 78px; font-style: italic; font-weight: 500; line-height: .8; }
.ninja-testimonials article.is-feature > small { margin-top: 10px; font-size: 8px; font-weight: 900; letter-spacing: .12em; }
.ninja-testimonials article.is-feature > p { margin: 20px 0 auto; color: #fff; font-size: 17px; font-weight: 900; }
.ninja-testimonials article.is-wide { grid-column: 2 / 4; }
.ninja-person { display: flex; align-items: center; gap: 8px; }
.ninja-person > span { display: grid; place-items: center; width: 27px; height: 27px; border-radius: 999px; background: #f7eee5; color: #a54921; font-size: 11px; font-weight: 900; }
.ninja-person p { margin: 0; }
.ninja-person b { display: block; font-size: 10px; }
.ninja-person small { display: block; margin-top: 2px; color: #a09283; font-size: 7px; font-weight: 800; }
.ninja-testimonials .is-feature .ninja-person { margin-top: 30px; }
.ninja-testimonials .is-feature .ninja-person > span { background: #fff; }
.ninja-testimonials .is-feature .ninja-person small { color: rgba(255,255,255,.75); }

.ninja-cta-wrap { padding: 0 20px 30px; background: #fdfcf9; }
.ninja-cta { position: relative; overflow: hidden; max-width: 1280px; margin: 0 auto; border-radius: 24px; background: #15100c; padding: 55px 24px; color: #fff; text-align: center; }
.ninja-cta-watermark { position: absolute; inset: 0; display: grid; place-items: center; color: rgba(255,255,255,.035); font-size: 190px; font-weight: 900; letter-spacing: -.08em; white-space: nowrap; user-select: none; }
.ninja-cta h2, .ninja-cta p, .ninja-cta .ninja-btn { position: relative; z-index: 1; }
.ninja-cta h2 { margin: 0; font-size: clamp(36px, 5vw, 66px); line-height: .92; font-weight: 900; letter-spacing: -.07em; }
.ninja-cta h2 em { color: #f26a2e; font-family: Georgia, serif; font-weight: 500; font-style: italic; }
.ninja-cta p { margin: 14px 0 22px; color: #d0c5ba; font-size: 12px; }
.ninja-cta .ninja-btn { display: inline-flex; }

.ninja-footer { background: #15100c; padding: 35px 24px 22px; color: #fff; }
.ninja-footer-main { display: grid; grid-template-columns: 1.6fr 1fr 1fr 1.15fr; gap: 35px; max-width: 1280px; margin: 0 auto; padding-bottom: 28px; border-bottom: 1px solid rgba(255,255,255,.13); }
.ninja-footer-brand { display: flex; align-items: center; gap: 9px; }
.ninja-footer-brand span { display: grid; place-items: center; width: 32px; height: 32px; border-radius: 8px; background: #f26a2e; color: #15100c; }
.ninja-footer-brand b { font-size: 16px; font-weight: 900; }
.ninja-footer-main > div > p { max-width: 285px; margin: 12px 0 0; color: #b1a499; font-size: 10px; line-height: 1.55; }
.ninja-footer-main small { display: block; margin-bottom: 12px; color: #e2763e; font-size: 7px; font-weight: 900; letter-spacing: .15em; }
.ninja-footer-main a { display: block; margin: 10px 0; color: #e3d9ce; font-size: 10px; font-weight: 700; text-decoration: none; }
.ninja-footer-main a:hover { color: #f26a2e; }
.ninja-footer-bottom { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 8px; max-width: 1280px; margin: 15px auto 0; color: #8d8176; font-size: 8px; }
.ninja-footer-bottom b { color: #c8beb4; }

@media (max-width: 900px) {
  .ninja-nav-wrap { padding: 13px 12px 0; }
  .ninja-nav { padding: 8px 9px 8px 16px; gap: 10px; }
  .ninja-brand img { width: 105px; }
  .ninja-nav-links { display: none; }
  .ninja-nav-actions { margin-left: auto; gap: 7px; }
  .ninja-nav-cta { padding: 9px 13px; font-size: 10px; }
  .ninja-burger { display: grid; }
  .ninja-nav-login { display: none; }
  .ninja-nav-user-copy { display: none; }
  .ninja-mobile-nav { position: absolute; top: 62px; left: 12px; right: 12px; display: grid; gap: 1px; border-radius: 14px; background: #fffdf9; padding: 8px; box-shadow: 0 12px 30px rgba(0,0,0,.14); }
  .ninja-mobile-nav a { padding: 10px; color: #15100c; font-size: 12px; font-weight: 800; text-decoration: none; }
  .ninja-hero { padding: 44px 16px 0; }
  .ninja-hero-inner { display: flex; flex-direction: column; align-items: stretch; min-height: 0; }
  .ninja-hero-copy { max-width: 100%; }
  .ninja-hero h1 { font-size: clamp(56px, 15vw, 82px); }
  .ninja-hero h2 { font-size: 20px; }
  .ninja-hero-copy > p { font-size: 13px; }
  .ninja-hero-actions { flex-direction: column; }
  .ninja-btn { width: 100%; }
  .ninja-checks { display: grid; grid-template-columns: 1fr; gap: 8px; }
  .ninja-hero-art { min-height: 390px; margin-top: 20px; }
  .ninja-blob { inset: 8% 1% 2% 1%; }
  .ninja-credit { top: 0; right: 2%; width: 210px; }
  .ninja-daily { top: 48%; left: 5%; }
  .ninja-active { right: 8%; bottom: 8%; }
  .ninja-marquee { width: calc(100% + 30px); margin-left: -15px; }
  .ninja-marquee div { justify-content: flex-start; gap: 24px; }
  .ninja-marquee span { font-size: 16px; }
  .ninja-trust { grid-template-columns: 1fr 1fr; gap: 18px 0; margin: 25px 0 0; border-radius: 14px; padding: 20px 10px; }
  .ninja-trust > div { border-right: 0; padding: 0 10px; }
  .ninja-how, .ninja-toolkit, .ninja-love { padding-left: 16px; padding-right: 16px; }
  .ninja-how h2, .ninja-toolkit h2 { font-size: 48px; }
  .ninja-steps { grid-template-columns: 1fr; gap: 12px; }
  .ninja-steps article { min-height: 215px; padding: 22px; }
  .ninja-tool-grid { grid-template-columns: 1fr; }
  .ninja-tool-grid article, .ninja-tool-grid article.is-dark, .ninja-tool-grid article.is-peach, .ninja-tool-grid article.is-safe { grid-column: auto; grid-row: auto; }
  .ninja-tool-grid h3 { font-size: 25px; }
  .ninja-withdraw { grid-template-columns: 1fr 1fr; }
  .ninja-testimonials { grid-template-columns: 1fr; }
  .ninja-testimonials article.is-feature, .ninja-testimonials article.is-wide { grid-column: auto; grid-row: auto; }
  .ninja-testimonials article.is-feature { min-height: 360px; }
  .ninja-cta { padding: 42px 18px; }
  .ninja-cta-watermark { font-size: 120px; }
  .ninja-footer { padding: 27px 16px 18px; }
  .ninja-footer-main { grid-template-columns: 1fr 1fr; gap: 24px; }
  .ninja-footer-main > div:first-child { grid-column: 1 / -1; }
  .ninja-footer-bottom { flex-direction: column; }
}


/* ===== Full-screen landing menu ===== */
.nm-shell { position: fixed; inset: 0; z-index: 100; display: flex; flex-direction: column; overflow-y: auto; background: #0e0b09; padding: 18px 18px calc(16px + env(safe-area-inset-bottom)); color: #fff; }
.nm-glow { position: fixed; border-radius: 999px; filter: blur(80px); pointer-events: none; }
.nm-glow-a { top: -120px; right: -100px; width: 320px; height: 320px; background: rgba(242,106,46,.34); }
.nm-glow-b { bottom: -120px; left: -100px; width: 280px; height: 280px; background: rgba(245,195,120,.1); }
.nm-top { position: relative; z-index: 1; display: flex; align-items: center; justify-content: space-between; }
.nm-logo img { display: block; width: 108px; height: auto; }
.nm-close { display: grid; place-items: center; width: 36px; height: 36px; border: 1px solid rgba(255,255,255,.2); border-radius: 999px; background: rgba(255,255,255,.06); color: #fff; }
.nm-user { position: relative; z-index: 1; display: flex; align-items: center; gap: 11px; margin-top: 25px; }
.nm-avatar { display: grid; place-items: center; flex: none; width: 51px; height: 51px; border-radius: 15px; background: #f26a2e; color: #15100c; font-size: 19px; font-weight: 900; }
.nm-user small { color: #f26a2e; font-size: 6.5px; font-weight: 900; letter-spacing: .14em; }
.nm-user h2 { margin: 2px 0 0; font-size: 21px; line-height: 1.05; font-weight: 900; letter-spacing: -.045em; }
.nm-user p { margin: 2px 0 0; color: #96897c; font-size: 8px; }
.nm-guest { position: relative; z-index: 1; margin-top: 26px; }
.nm-kicker { color: #f26a2e; font-size: 7px; font-weight: 900; letter-spacing: .16em; }
.nm-guest h2 { margin: 7px 0 0; font-size: 35px; line-height: .94; font-weight: 900; letter-spacing: -.06em; }
.nm-guest h2 em { color: #f26a2e; font-family: Georgia, serif; font-weight: 500; font-style: italic; }
.nm-guest > p { margin: 11px 0 16px; color: #a39689; font-size: 11px; line-height: 1.5; }
.nm-guest > div { display: grid; grid-template-columns: 1.25fr .75fr; gap: 7px; }
.nm-primary, .nm-secondary { display: flex; align-items: center; justify-content: center; gap: 6px; border-radius: 9px; padding: 12px 10px; font-size: 10px; font-weight: 900; text-decoration: none; }
.nm-primary { background: #f26a2e; color: #fff; }
.nm-secondary { border: 1px solid rgba(255,255,255,.2); color: #fff; }
.nm-dashboard { position: relative; z-index: 1; display: flex; align-items: center; justify-content: space-between; margin-top: 15px; border-radius: 9px; background: #f26a2e; padding: 13px 14px; color: #15100c; font-size: 11px; font-weight: 900; text-decoration: none; }
.nm-links { position: relative; z-index: 1; display: grid; gap: 1px; margin-top: 21px; }
.nm-links > p { margin: 0 0 5px; color: #82766a; font-size: 6.5px; font-weight: 900; letter-spacing: .15em; }
.nm-links a { display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid rgba(255,255,255,.1); padding: 13px 2px; color: #fff; font-size: 13px; font-weight: 700; text-decoration: none; }
.nm-links a > span { display: flex; align-items: center; gap: 8px; }
.nm-links a svg:first-child { width: 15px; color: #f26a2e; }
.nm-links a > svg:last-child { width: 14px; color: #655b51; }
.nm-quick { position: relative; z-index: 1; display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-top: 14px; }
.nm-quick a { display: flex; align-items: center; gap: 6px; border: 1px solid rgba(255,255,255,.13); border-radius: 8px; padding: 10px; color: #d6c9bd; font-size: 9px; font-weight: 700; text-decoration: none; }
.nm-quick a svg { width: 14px; color: #f26a2e; }
.nm-footer { position: relative; z-index: 1; display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-top: auto; padding-top: 18px; color: #7d7064; font-size: 7px; }
.nm-footer p { display: flex; align-items: center; gap: 5px; margin: 0; }
.nm-footer p span { width: 5px; height: 5px; border-radius: 999px; background: #35d06a; box-shadow: 0 0 0 3px rgba(53,208,106,.12); }
.nm-footer button, .nm-footer a { display: inline-flex; align-items: center; gap: 4px; border: 0; border-radius: 7px; background: rgba(255,255,255,.06); padding: 8px 9px; color: #e5a28d; font: inherit; font-size: 8px; font-weight: 800; text-decoration: none; }
.nm-fade-enter-active, .nm-fade-leave-active { transition: opacity .22s ease; }
.nm-fade-enter-from, .nm-fade-leave-to { opacity: 0; }
.nm-fade-enter-active .nm-user, .nm-fade-enter-active .nm-guest, .nm-fade-enter-active .nm-dashboard { animation: nmIn .4s cubic-bezier(.16,1,.3,1) both; }
.nm-fade-enter-active .nm-links, .nm-fade-enter-active .nm-quick { animation: nmIn .4s .06s cubic-bezier(.16,1,.3,1) both; }
@keyframes nmIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }
</style>
