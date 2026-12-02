<script setup lang="ts">
import { Search } from 'lucide-vue-next'

export interface Filters {
  categories: string[]
  brands: string[]
  priceMin: number
  priceMax: number
}

// "No price filter" sentinels — same values CatalogView uses for its URL ↔ state mapping.
const PRICE_NO_MIN = 0
const PRICE_NO_MAX = 999999

const props = defineProps<{
  isOpen: boolean
  modelValue: Filters
  /** From the products API meta — min/max over the current category/brand selection. */
  priceRange?: { min: number | null; max: number | null } | null
}>()

const emit = defineEmits<{
  'update:modelValue': [Filters]
  close: []
}>()

const categoriesStore = useCategoriesStore()
const brandsStore = useBrandsStore()

const local = reactive<Filters>({ ...props.modelValue })

watch(
  () => props.modelValue,
  (val) => Object.assign(local, val),
  { deep: true },
)

function emitChange() {
  emit('update:modelValue', { ...local })
}

// ─── Categories ───────────────────────────────────────────────────────────────
function toggleCategory(slug: string) {
  const idx = local.categories.indexOf(slug)
  if (idx === -1) local.categories.push(slug)
  else local.categories.splice(idx, 1)
  emitChange()
}

// ─── Price range ──────────────────────────────────────────────────────────────
// One continuous range per category: the bounds come from the API's
// `meta.priceRange`, which is computed over the category/brand filters but not
// the price filter — so the slider's ends stay put while the user drags.
const priceBounds = computed(() => {
  const min = props.priceRange?.min
  const max = props.priceRange?.max
  if (min == null || max == null) return null
  const lo = Math.floor(min)
  const hi = Math.ceil(max)
  return hi > lo ? { min: lo, max: hi } : null
})

const draftMin = ref(0)
const draftMax = ref(0)

function clampToBounds(value: number) {
  const b = priceBounds.value
  if (!b) return value
  return Math.min(Math.max(value, b.min), b.max)
}

function resetDraft() {
  const b = priceBounds.value
  if (!b) return
  draftMin.value = local.priceMin > PRICE_NO_MIN ? clampToBounds(local.priceMin) : b.min
  draftMax.value = local.priceMax < PRICE_NO_MAX ? clampToBounds(local.priceMax) : b.max
}

watch([priceBounds, () => local.priceMin, () => local.priceMax], resetDraft, {
  immediate: true,
})

function onMinInput(e: Event) {
  draftMin.value = Math.min(Number((e.target as HTMLInputElement).value), draftMax.value)
}

function onMaxInput(e: Event) {
  draftMax.value = Math.max(Number((e.target as HTMLInputElement).value), draftMin.value)
}

/** Writes the draft to the filters; a thumb at its bound means "no limit" on that side. */
function commitPrice() {
  const b = priceBounds.value
  if (!b) return
  let lo = clampToBounds(Math.round(draftMin.value || b.min))
  let hi = clampToBounds(Math.round(draftMax.value || b.max))
  if (lo > hi) [lo, hi] = [hi, lo]
  draftMin.value = lo
  draftMax.value = hi

  const nextMin = lo <= b.min ? PRICE_NO_MIN : lo
  const nextMax = hi >= b.max ? PRICE_NO_MAX : hi
  if (nextMin === local.priceMin && nextMax === local.priceMax) return
  local.priceMin = nextMin
  local.priceMax = nextMax
  emitChange()
}

const trackFill = computed(() => {
  const b = priceBounds.value
  if (!b) return {}
  const span = b.max - b.min
  return {
    '--from': `${((draftMin.value - b.min) / span) * 100}%`,
    '--to': `${((draftMax.value - b.min) / span) * 100}%`,
  }
})

// ─── Brands ───────────────────────────────────────────────────────────────────
const brandSearch = ref('')
const brandSearchDebounced = ref('')

let brandTimer: ReturnType<typeof setTimeout>
watch(brandSearch, (val) => {
  clearTimeout(brandTimer)
  brandTimer = setTimeout(() => {
    brandSearchDebounced.value = val.trim()
  }, 300)
})

watch(brandSearchDebounced, (val) => {
  if (val.length === 0 || val.length >= 2) {
    brandsStore.fetchBrands(val.length >= 2 ? val : undefined)
  }
})

function toggleBrand(slug: string) {
  const idx = local.brands.indexOf(slug)
  if (idx === -1) local.brands.push(slug)
  else local.brands.splice(idx, 1)
  emitChange()
}

onMounted(() => brandsStore.fetchBrands())
onBeforeUnmount(() => clearTimeout(brandTimer))
</script>

<template>
  <aside :class="['catalog-filters', { 'catalog-filters--open': isOpen }]">
    <div class="catalog-filters__head">
      <span class="catalog-filters__title">Фільтри</span>
      <button
        class="catalog-filters__close"
        type="button"
        @click="$emit('close')"
      >
        ✕
      </button>
    </div>

    <slot name="chips" />

    <!-- Categories -->
    <div class="catalog-filters__section">
      <span class="catalog-filters__label">Категорії</span>
      <template
        v-for="cat in categoriesStore.categories"
        :key="cat.id"
      >
        <label class="catalog-filters__check">
          <input
            type="checkbox"
            :checked="local.categories.includes(cat.slug)"
            @change="toggleCategory(cat.slug)"
          />
          {{ cat.name }}
        </label>
        <label
          v-for="sub in cat.subcategories"
          :key="sub.id"
          class="catalog-filters__check catalog-filters__check--sub"
        >
          <input
            type="checkbox"
            :checked="local.categories.includes(sub.slug)"
            @change="toggleCategory(sub.slug)"
          />
          {{ sub.name }}
        </label>
      </template>
    </div>

    <!-- Price range -->
    <div
      v-if="priceBounds"
      class="catalog-filters__section"
    >
      <span class="catalog-filters__label">Ціна, ₴</span>

      <div class="catalog-filters__price-inputs">
        <input
          v-model.number="draftMin"
          class="catalog-filters__price-input"
          type="number"
          inputmode="numeric"
          :min="priceBounds.min"
          :max="priceBounds.max"
          aria-label="Ціна від"
          @change="commitPrice"
        />
        <span class="catalog-filters__price-dash">–</span>
        <input
          v-model.number="draftMax"
          class="catalog-filters__price-input"
          type="number"
          inputmode="numeric"
          :min="priceBounds.min"
          :max="priceBounds.max"
          aria-label="Ціна до"
          @change="commitPrice"
        />
      </div>

      <div
        class="catalog-filters__range"
        :style="trackFill"
      >
        <input
          class="catalog-filters__range-thumb"
          type="range"
          :min="priceBounds.min"
          :max="priceBounds.max"
          :value="draftMin"
          aria-label="Мінімальна ціна"
          @input="onMinInput"
          @change="commitPrice"
        />
        <input
          class="catalog-filters__range-thumb"
          type="range"
          :min="priceBounds.min"
          :max="priceBounds.max"
          :value="draftMax"
          aria-label="Максимальна ціна"
          @input="onMaxInput"
          @change="commitPrice"
        />
      </div>
    </div>

    <!-- Brands -->
    <div class="catalog-filters__section">
      <span class="catalog-filters__label">Бренди</span>

      <div class="catalog-filters__search">
        <Search
          :size="14"
          class="catalog-filters__search-icon"
        />
        <input
          v-model="brandSearch"
          class="catalog-filters__search-input"
          type="text"
          placeholder="Пошук бренду..."
        />
      </div>

      <div class="catalog-filters__brand-list">
        <div
          v-if="brandsStore.loading"
          class="catalog-filters__brand-loading"
        >
          <div
            v-for="n in 4"
            :key="n"
            class="catalog-filters__brand-shimmer"
          />
        </div>
        <template v-else>
          <label
            v-for="brand in brandsStore.brands"
            :key="brand.slug"
            class="catalog-filters__check"
          >
            <input
              type="checkbox"
              :checked="local.brands.includes(brand.slug)"
              @change="toggleBrand(brand.slug)"
            />
            <span class="catalog-filters__brand-name">{{ brand.name }}</span>
            <span class="catalog-filters__brand-count">({{ brand.count }})</span>
          </label>
          <p
            v-if="!brandsStore.brands.length"
            class="catalog-filters__no-results"
          >
            Нічого не знайдено
          </p>
        </template>
      </div>
    </div>
  </aside>
</template>

<style lang="scss">
@use '~/assets/styles/variables' as *;
@use '~/assets/styles/mixins' as mixins;
.catalog-filters {
  position: fixed;
  left: 0;
  top: 0;
  bottom: 0;
  background: $color-white;
  z-index: $z-modal;
  padding: 24px;
  width: 300px;
  overflow-y: auto;
  transform: translateX(-100%);
  transition: transform $transition-base;
  box-shadow: $shadow-xl;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 24px;

  &--open {
    transform: translateX(0);
  }

  @include mixins.respond-to(notebook) {
    position: static;
    width: 240px;
    background: none;
    z-index: auto;
    padding: 0;
    overflow-y: visible;
    transform: none;
    transition: none;
    box-shadow: none;
  }

  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;

    @include mixins.respond-to(notebook) {
      display: none;
    }
  }

  &__title {
    font-size: $font-size-lg;
    font-weight: $font-weight-semibold;
  }

  &__close {
    width: 32px;
    height: 32px;
    background: $color-gray-100;
    border-radius: $radius-full;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  &__section {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  &__label {
    font-size: $font-size-sm;
    font-weight: $font-weight-semibold;
    color: $color-gray-700;
    margin-bottom: 4px;
  }

  &__check {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: $font-size-sm;
    color: $color-gray-600;
    cursor: pointer;
    line-height: 1.4;

    &--sub {
      margin-left: 22px;
      color: $color-gray-500;
    }

    input[type='checkbox'] {
      // Custom-drawn instead of accent-color: accent-color's checkmark
      // rendering isn't consistent across browsers, so the checked state
      // silently falls back to a dark default in some of them.
      appearance: none;
      position: relative;
      flex-shrink: 0;
      width: 15px;
      height: 15px;
      margin: 0;
      border: 1.5px solid $color-gray-300;
      border-radius: $radius-sm;
      background: $color-white;
      cursor: pointer;
      transition:
        background $transition-fast,
        border-color $transition-fast;

      &:checked {
        background: $color-primary;
        border-color: $color-primary;

        &::after {
          content: '';
          position: absolute;
          left: 4px;
          top: 1px;
          width: 4px;
          height: 8px;
          border: solid $color-white;
          border-width: 0 2px 2px 0;
          transform: rotate(45deg);
        }
      }
    }
  }

  &__price-inputs {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  &__price-input {
    flex: 1;
    min-width: 0;
    padding: 8px 10px;
    border: 1px solid $color-gray-200;
    border-radius: $radius-md;
    font-size: $font-size-sm;
    color: $color-gray-900;
    outline: none;
    transition: border-color $transition-fast;
    appearance: textfield;

    &::-webkit-outer-spin-button,
    &::-webkit-inner-spin-button {
      appearance: none;
      margin: 0;
    }

    &:focus {
      border-color: $color-primary;
    }
  }

  &__price-dash {
    color: $color-gray-400;
    flex-shrink: 0;
  }

  // Two native range inputs stacked on one track: the inputs themselves ignore
  // pointer events so only their thumbs are grabbable, which lets both thumbs
  // share the full width.
  &__range {
    --thumb-size: 18px;

    position: relative;
    height: var(--thumb-size);
    margin: 4px calc(var(--thumb-size) / 2) 0;

    &::before {
      content: '';
      position: absolute;
      inset: calc(50% - 2px) 0 auto;
      height: 4px;
      border-radius: $radius-full;
      background: linear-gradient(
        to right,
        $color-gray-200 var(--from, 0%),
        $color-primary var(--from, 0%),
        $color-primary var(--to, 100%),
        $color-gray-200 var(--to, 100%)
      );
    }
  }

  &__range-thumb {
    position: absolute;
    inset: 0 calc(var(--thumb-size) / -2);
    width: calc(100% + var(--thumb-size));
    height: 100%;
    margin: 0;
    background: none;
    appearance: none;
    pointer-events: none;

    &::-webkit-slider-thumb {
      width: var(--thumb-size);
      height: var(--thumb-size);
      border: 2px solid $color-primary;
      border-radius: $radius-full;
      background: $color-white;
      box-shadow: $shadow-sm;
      cursor: pointer;
      pointer-events: auto;
      appearance: none;
    }

    &::-moz-range-thumb {
      width: var(--thumb-size);
      height: var(--thumb-size);
      border: 2px solid $color-primary;
      border-radius: $radius-full;
      background: $color-white;
      box-shadow: $shadow-sm;
      cursor: pointer;
      pointer-events: auto;
      box-sizing: border-box;
    }

    &::-moz-range-track {
      background: none;
    }

    &:focus-visible::-webkit-slider-thumb {
      outline: 2px solid $color-primary-light;
      outline-offset: 2px;
    }
  }

  &__search {
    position: relative;
    display: flex;
    align-items: center;
  }

  &__search-icon {
    position: absolute;
    left: 10px;
    color: $color-gray-400;
    pointer-events: none;
  }

  &__search-input {
    width: 100%;
    padding: 8px 10px 8px 32px;
    border: 1px solid $color-gray-200;
    border-radius: $radius-md;
    font-size: $font-size-sm;
    color: $color-gray-900;
    outline: none;
    transition: border-color $transition-fast;

    &::placeholder {
      color: $color-gray-400;
    }

    &:focus {
      border-color: $color-primary;
    }
  }

  &__brand-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
    max-height: 220px;
    padding-right: 6px;
    overflow-y: auto;
  }

  &__brand-name {
    flex: 1;
  }

  &__brand-count {
    color: $color-gray-400;
    font-size: $font-size-xs;
    flex-shrink: 0;
  }

  &__brand-loading {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  &__brand-shimmer {
    height: 18px;
    border-radius: $radius-sm;
    background: linear-gradient(
      90deg,
      $color-gray-100 25%,
      $color-gray-50 50%,
      $color-gray-100 75%
    );
    background-size: 200% 100%;
    animation: shimmer 1.2s infinite;
  }

  &__no-results {
    font-size: $font-size-xs;
    color: $color-gray-400;
    margin: 0;
  }
}

@keyframes shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}
</style>
