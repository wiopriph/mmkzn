<script setup lang="ts">
// Блок контактов - фреймы 13080:13111 (1280x960) и 13228:5041 (моб. 390x800).
// Десктоп: слева иконки 70px, справа у края телефоны 64 и 48, адрес и почта 48;
// вертикальная линия по центру идет вдоль телефонов и адреса, горизонтальная -
// от иконки конверта до центра. Ниже знак 428px по центру и мессенджеры справа.
// Мобилка: все в столбик по центру, иконки 48px.
// Сами контакты общие для сайта (contacts.yml), здесь только подписи.
defineProps<{
  title: string
  telegramLabel: string
  maxLabel: string
}>();

const { data: contacts } = useContacts();
</script>

<template>
  <section
    v-if="contacts"
    class="info"
  >
    <div class="container">
      <h2 class="visually-hidden">
        {{ title }}
      </h2>

      <div
        v-reveal
        class="grid"
      >
        <div class="row row-phones">
          <IconPhoneLine class="icon" />

          <p class="value">
            <a
              :href="`tel:${contacts.phone.tel}`"
              class="phone-main"
            >{{ contacts.phone.display }}</a>

            <a
              :href="`tel:${contacts.dispatcher.tel}`"
              class="phone-second"
            >{{ contacts.dispatcher.display }}</a>
          </p>
        </div>

        <div class="row row-address">
          <IconMapMarked class="icon" />

          <div class="address-cell">
            <address class="address">
              {{ contacts.address }}
            </address>
          </div>
        </div>

        <div class="row row-email">
          <IconEnvelope class="icon" />

          <p class="value">
            <a
              :href="`mailto:${contacts.email}`"
              class="email"
            >{{ contacts.email }}</a>
          </p>
        </div>
      </div>

      <img
        v-reveal
        src="/design/contacts/sign.svg"
        alt=""
        width="428"
        height="339"
        loading="lazy"
        class="sign"
      >

      <div
        v-reveal
        class="social"
      >
        <a
          :href="contacts.telegram"
          target="_blank"
          rel="noopener"
          :aria-label="telegramLabel"
          class="social-link"
        >
          <IconTelegram />
        </a>

        <a
          :href="contacts.max"
          target="_blank"
          rel="noopener"
          :aria-label="maxLabel"
          class="social-link"
        >
          <IconMax />
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
.info {
  padding-block: calc(var(--spacing) * 12.5) calc(var(--spacing) * 12.25);
  background: var(--color-paper);
  color: var(--color-ink);

  @include from-lg {
    padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 14.75);
  }
}

.row {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;

  @include from-lg {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: start;
    text-align: right;
  }
}

.icon {
  width: calc(var(--spacing) * 12);
  height: calc(var(--spacing) * 12);

  @include from-lg {
    width: calc(var(--spacing) * 17.5);
    height: calc(var(--spacing) * 17.5);
  }
}

.value {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-weight: 500;

  @include from-lg {
    align-items: flex-end;
    align-self: stretch;
    justify-content: center;
  }
}

// рамка-линия на всей ячейке, сам адрес уже ячейки
.address-cell {
  @include from-lg {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    align-self: stretch;
  }
}

// вертикальная линия макета идет от верха телефонов до низа адреса
.row-phones .value,
.address-cell {
  @include from-lg {
    border-left: 1px solid var(--color-ink-strong);
  }
}

.row-phones {
  @include from-lg {
    min-height: calc(var(--spacing) * 47.5);

    .value {
      justify-content: flex-start;
    }
  }
}

.phone-main {
  margin-top: calc(var(--spacing) * 2.5);
  font-size: var(--text-h3);
  line-height: 1.1;

  @include from-lg {
    margin-top: 0;
    font-size: var(--text-h2);
  }
}

.phone-second {
  margin-top: calc(var(--spacing) * 3.75);
  font-size: var(--text-card);
  line-height: 1.1;

  @include from-lg {
    margin-top: calc(var(--spacing) * 2.5);
    font-size: 3rem; // 48/52.8, токена нет
  }
}

.row-address {
  margin-top: calc(var(--spacing) * 7.5);

  @include from-lg {
    margin-top: 0;
    min-height: calc(var(--spacing) * 17.5);
  }
}

.address {
  max-width: 22.875rem;
  margin-top: calc(var(--spacing) * 5);
  font-style: normal;
  font-weight: 400;
  @include text-body;

  @include from-lg {
    max-width: 26.5rem; // перенос после "г. Казань", как в макете
    margin-top: 0;
  }
}

// моб.: линия во всю ширину над конвертом и короткая вертикальная под ним
.row-email {
  margin-top: calc(var(--spacing) * 10);
  border-top: 1px solid var(--color-ink-strong);

  @include from-lg {
    margin-top: 0;
    min-height: calc(var(--spacing) * 17.5);
    border-top: 0;
  }

  .value::before {
    content: '';
    width: 1px;
    height: calc(var(--spacing) * 15.5);
    margin-block: calc(var(--spacing) * 2.5);
    background: var(--color-ink-strong);

    @include from-lg {
      content: none;
    }
  }

  // десктоп: линия от x119 до центра на середине высоты строки
  @include from-lg {
    &::before {
      content: '';
      position: absolute;
      top: 50%;
      left: calc(var(--spacing) * 29.75);
      width: calc(50% - var(--spacing) * 29.75);
      height: 1px;
      background: var(--color-ink-strong);
    }
  }
}

.email {
  font-size: var(--text-card);
  line-height: 1.1;

  @include from-lg {
    font-size: 3rem;
  }
}

.phone-main,
.phone-second,
.email {
  transition: color 0.2s;

  &:hover,
  &:focus-visible {
    color: var(--color-brand);
  }
}

.sign {
  display: block;
  width: calc(var(--spacing) * 32.5);
  height: auto;
  margin: calc(var(--spacing) * 8.25) auto 0;

  @include from-lg {
    width: 26.75rem;
    margin-top: calc(var(--spacing) * 22.5);
  }
}

.social {
  display: flex;
  justify-content: center;
  gap: calc(var(--spacing) * 2.5);
  margin-top: calc(var(--spacing) * 8.5);

  @include from-lg {
    justify-content: flex-end;
    gap: calc(var(--spacing) * 5);
    margin-top: calc(var(--spacing) * 3);
  }
}

.social-link {
  display: block;
  transition: color 0.2s;

  &:hover,
  &:focus-visible {
    color: var(--color-brand);
  }

  :deep(svg) {
    display: block;
    width: calc(var(--spacing) * 12);
    height: calc(var(--spacing) * 12);

    @include from-lg {
      width: calc(var(--spacing) * 17.5);
      height: calc(var(--spacing) * 17.5);
    }
  }
}
</style>
