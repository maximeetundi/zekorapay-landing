<script setup lang="ts">
import {
  ArrowLeftRight,
  Bell,
  Building2,
  Coins,
  CreditCard,
  Heart,
  QrCode,
  Send,
  ShoppingBag,
  Users,
  Wallet,
} from "lucide-vue-next";
import { computed, ref } from "vue";

const { locale } = useI18n();
const isEn = computed(() => locale.value === "en");

type CurrencyKey = "XAF" | "EUR" | "USDT";
const activeCurrency = ref<CurrencyKey>("XAF");

const metrics: Record<CurrencyKey, { balance: string; crypto: string; volume: string }> = {
  XAF: { balance: "357 500 FCFA", crypto: "42 800 FCFA", volume: "185 000 FCFA" },
  EUR: { balance: "545,00 €", crypto: "65,25 €", volume: "282,00 €" },
  USDT: { balance: "592.40 USDT", crypto: "70.90 USDT", volume: "306.50 USDT" },
};

const quickActions = [
  { icon: QrCode, fr: "Scanner", en: "Scan", bg: "bg-indigo-50 text-indigo-600 dark:bg-indigo-500/15 dark:text-indigo-300" },
  { icon: ArrowLeftRight, fr: "Retrait / Dépôt", en: "Deposit / Cashout", bg: "bg-emerald-50 text-emerald-600 dark:bg-emerald-500/15 dark:text-emerald-300" },
  { icon: Send, fr: "Transférer", en: "Transfer", bg: "bg-sky-50 text-sky-600 dark:bg-sky-500/15 dark:text-sky-300" },
  { icon: ShoppingBag, fr: "Marketplace", en: "Marketplace", bg: "bg-orange-50 text-orange-600 dark:bg-orange-500/15 dark:text-orange-300" },
  { icon: Heart, fr: "Campagnes", en: "Campaigns", bg: "bg-rose-50 text-rose-600 dark:bg-rose-500/15 dark:text-rose-300" },
  { icon: CreditCard, fr: "Cartes", en: "Cards", bg: "bg-purple-50 text-purple-600 dark:bg-purple-500/15 dark:text-purple-300" },
  { icon: Users, fr: "Associations", en: "Associations", bg: "bg-teal-50 text-teal-600 dark:bg-teal-500/15 dark:text-teal-300" },
  { icon: Building2, fr: "Entreprise", en: "Business", bg: "bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-200" },
] as const;
</script>

<template>
  <div class="relative mx-auto w-full max-w-xl select-none">
    <!-- Desktop App Frame (shown on md+ screens) -->
    <div class="hidden overflow-hidden rounded-2xl border border-slate-200/90 bg-white shadow-2xl shadow-slate-200/70 dark:border-slate-700/80 dark:bg-slate-900 dark:shadow-black/50 md:block">
      <!-- Window chrome -->
      <div class="flex items-center justify-between border-b border-slate-100 bg-slate-50 px-4 py-2.5 dark:border-slate-800 dark:bg-slate-950/70">
        <div class="flex items-center gap-1.5">
          <span class="h-2.5 w-2.5 rounded-full bg-red-400" />
          <span class="h-2.5 w-2.5 rounded-full bg-amber-400" />
          <span class="h-2.5 w-2.5 rounded-full bg-emerald-400" />
          <span class="ml-2 text-[11px] font-semibold text-slate-400 dark:text-slate-500">app.zekorapay.com</span>
        </div>

        <!-- Currency Switcher -->
        <div class="flex items-center gap-1 rounded-lg bg-white p-0.5 ring-1 ring-slate-200 dark:bg-slate-900 dark:ring-slate-700">
          <button
            v-for="cur in (['XAF', 'EUR', 'USDT'] as const)"
            :key="cur"
            type="button"
            class="rounded-md px-2 py-0.5 text-[10px] font-bold transition"
            :class="activeCurrency === cur ? 'bg-slate-900 text-white dark:bg-emerald-500 dark:text-slate-950' : 'text-slate-500 hover:text-slate-800 dark:text-slate-400 dark:hover:text-white'"
            @click="activeCurrency = cur"
          >
            {{ cur }}
          </button>
        </div>
      </div>

      <!-- Coded Dashboard Preview -->
      <div class="grid grid-cols-12 bg-slate-50/60 dark:bg-slate-950/40">
        <!-- Mini Sidebar -->
        <aside class="col-span-4 border-r border-slate-100 bg-white p-3.5 dark:border-slate-800 dark:bg-slate-900">
          <BrandLogo size="sm" />
          <nav class="mt-4 space-y-1 text-[11px] font-semibold">
            <div class="rounded-lg bg-orange-50 px-2.5 py-1.5 text-orange-700 dark:bg-orange-500/15 dark:text-orange-300">
              {{ isEn ? "Dashboard" : "Tableau de bord" }}
            </div>
            <div class="px-2.5 py-1.5 text-slate-500 dark:text-slate-400">
              {{ isEn ? "Wallets" : "Portefeuilles" }}
            </div>
            <div class="px-2.5 py-1.5 text-slate-500 dark:text-slate-400">
              {{ isEn ? "Virtual Cards" : "Mes Cartes" }}
            </div>
            <div class="px-2.5 py-1.5 text-slate-500 dark:text-slate-400">
              {{ isEn ? "Transfers" : "Transferts" }}
            </div>
            <div class="px-2.5 py-1.5 text-slate-500 dark:text-slate-400">
              {{ isEn ? "Associations" : "Associations" }}
            </div>
          </nav>
        </aside>

        <!-- Main Workspace -->
        <div class="col-span-8 p-4">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-[11px] font-medium text-slate-400 dark:text-slate-500">
                {{ isEn ? "Welcome back" : "Bienvenue sur ZekoraPay" }}
              </p>
              <p class="text-sm font-extrabold text-slate-900 dark:text-white">
                {{ isEn ? "Personal & Business Cockpit" : "Cockpit Personnel & Pro" }}
              </p>
            </div>
            <span class="flex h-7 w-7 items-center justify-center rounded-lg border border-slate-200 bg-white text-slate-500 dark:border-slate-700 dark:bg-slate-800 dark:text-slate-300">
              <Bell class="h-3.5 w-3.5" />
            </span>
          </div>

          <!-- 4 KPI Cards -->
          <div class="mt-3.5 grid grid-cols-2 gap-2.5">
            <div class="rounded-xl border border-orange-200/70 bg-gradient-to-br from-orange-50 to-amber-50/70 p-2.5 dark:border-orange-500/20 dark:from-orange-500/10 dark:to-slate-900">
              <div class="flex items-center justify-between text-orange-600 dark:text-orange-400">
                <span class="text-[10px] font-bold">{{ isEn ? "Total Balance" : "Solde Total" }}</span>
                <Wallet class="h-3.5 w-3.5" />
              </div>
              <p class="mt-1 text-sm font-black text-slate-900 dark:text-white">{{ metrics[activeCurrency].balance }}</p>
            </div>

            <div class="rounded-xl border border-sky-200/70 bg-gradient-to-br from-sky-50 to-cyan-50/70 p-2.5 dark:border-sky-500/20 dark:from-sky-500/10 dark:to-slate-900">
              <div class="flex items-center justify-between text-sky-600 dark:text-sky-400">
                <span class="text-[10px] font-bold">{{ isEn ? "Crypto Wallet" : "Portefeuille Crypto" }}</span>
                <Coins class="h-3.5 w-3.5" />
              </div>
              <p class="mt-1 text-sm font-black text-slate-900 dark:text-white">{{ metrics[activeCurrency].crypto }}</p>
            </div>

            <div class="rounded-xl border border-purple-200/70 bg-gradient-to-br from-purple-50 to-indigo-50/70 p-2.5 dark:border-purple-500/20 dark:from-purple-500/10 dark:to-slate-900">
              <div class="flex items-center justify-between text-purple-600 dark:text-purple-400">
                <span class="text-[10px] font-bold">{{ isEn ? "Active Cards" : "Cartes Actives" }}</span>
                <CreditCard class="h-3.5 w-3.5" />
              </div>
              <p class="mt-1 text-sm font-black text-slate-900 dark:text-white">3 Visa / MC</p>
            </div>

            <div class="rounded-xl border border-emerald-200/70 bg-gradient-to-br from-emerald-50 to-teal-50/70 p-2.5 dark:border-emerald-500/20 dark:from-emerald-500/10 dark:to-slate-900">
              <div class="flex items-center justify-between text-emerald-600 dark:text-emerald-400">
                <span class="text-[10px] font-bold">{{ isEn ? "Transfers Today" : "Transferts du jour" }}</span>
                <ArrowLeftRight class="h-3.5 w-3.5" />
              </div>
              <p class="mt-1 text-sm font-black text-slate-900 dark:text-white">{{ metrics[activeCurrency].volume }}</p>
            </div>
          </div>

          <!-- Quick Actions -->
          <div class="mt-3.5 rounded-xl border border-slate-100 bg-white p-3 dark:border-slate-800 dark:bg-slate-900">
            <p class="text-[10px] font-bold uppercase tracking-wider text-slate-400 dark:text-slate-500">
              {{ isEn ? "Quick Actions" : "Actions Rapides" }}
            </p>
            <div class="mt-2 grid grid-cols-4 gap-2">
              <div
                v-for="act in quickActions"
                :key="act.en"
                class="flex flex-col items-center gap-1 rounded-lg p-1.5 text-center transition hover:bg-slate-50 dark:hover:bg-slate-800/70"
              >
                <span class="flex h-7 w-7 items-center justify-center rounded-lg" :class="act.bg">
                  <component :is="act.icon" class="h-3.5 w-3.5" />
                </span>
                <span class="text-[9px] font-semibold leading-tight text-slate-600 dark:text-slate-300">
                  {{ isEn ? act.en : act.fr }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Mobile App Frame (shown on small mobile screens < md) -->
    <div class="block md:hidden">
      <PhoneMockup />
    </div>
  </div>
</template>
