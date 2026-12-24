<template lang="">
    <nav id="nav" :class="{ show: visible }"  class="fixed inset-x-0 top-0 w-full h-22 lg:h-28 flex items-center justify-between px-4 py-1 border border-[#EEEEEE] bg-white z-50">
        <a href="#inicio" class="h-full flex items-center">
            <img
                class="h-full w-auto object-contain"
                src="/images/logo.png"
                alt="Logo"
            />
        </a>
    <Icon icon="mdi:menu" class="text-primary_purple text-4xl cursor-pointer lg:hidden" @click="toggleSidebar()" />
    <ul class="gap-x-6 lg:text-lg font-bold text-[#242424] hidden lg:flex items-center justify-center">
    <li class="hover:underline hover:underline-offset-2 hover:text-primary_purple"><a href="#inicio">INICIO</a></li>
    <li class="hover:underline hover:underline-offset-2 hover:text-primary_purple"><a href="#sucursales">SUCURSALES</a></li>
    <li class="hover:underline hover:underline-offset-2 hover:text-primary_purple"><a href="#municipios">MUNICIPIOS</a></li>
    <li class="hover:underline hover:underline-offset-2 hover:text-primary_purple"><a href="#marcas">MARCAS</a></li>
    <li class="hover:underline hover:underline-offset-2 hover:text-primary_purple"><a href="#contacto">CONTACTO</a></li>
    <li class="py-1 px-2 flex items-center justify-center gap-x-2 bg-primary_purple hover:bg-secondary_purple_purple text-white cursor-pointer">
        <a href="https://sexshopmatamoros.com/" target="_blank">
            TIENDA
        </a>
        <Icon icon="mdi:shopping" class="text-white text-xl"/>
    </li>
    </ul>
    </nav>

    <Transition name="sidebar">
        <div
        v-if="showSidebar"
        class="fixed inset-0 z-50 lg:hidden"
        @click.self="toggleSidebar"
        >
        <!-- sidebar -->
        <aside
            v-if="showSidebar"
            class="fixed top-0 left-0 h-screen w-[85%] max-w-sm bg-slate-50/95 z-50 lg:hidden"
            @touchstart="startDrag"
            @touchmove="onDrag"
            @touchend="endDrag"
        >

            <ul class="flex flex-col gap-6 p-8 text-lg font-bold border-b border-[#EEEEEE]">

                <li class="hover:text-primary_purple">
                    <a href="#inicio" @click="toggleSidebar">
                        INICIO
                    </a>
                </li>

                <li class="hover:text-primary_purple">
                    <a href="#sucursales" @click="toggleSidebar">
                        SUCURSALES
                    </a>
                </li>

                <li class="hover:text-primary_purple">
                    <a href="#municipios" @click="toggleSidebar">
                        MUNICIPIOS
                    </a>
                </li>

                <li class="hover:text-primary_purple">
                    <a href="#marcas" @click="toggleSidebar">
                        MARCAS
                    </a>
                </li>

                <li class="hover:text-primary_purple">
                    <a href="#contacto" @click="toggleSidebar">
                        CONTACTO
                    </a>
                </li>
                
                
                
            </ul>
            <li class="w-5/6 max-w-xs mx-auto py-1 mt-8 flex items-center justify-center gap-x-2 bg-primary_purple hover:bg-secondary_purple_purple text-white cursor-pointer">
                <a href="https://sexshopmatamoros.com/" target="_blank">
                    TIENDA
                </a>
                <Icon icon="mdi:shopping" class="text-white text-xl"/>
            </li>

        </aside>
    </div>
</Transition>
</template>
<style scoped>
#nav {

    opacity: 0;
    transform: translateY(-100%);
    filter: blur(4px);

    transition:
        transform 0.4s ease,
        opacity 0.4s ease,
        filter 0.4s ease;
}

#nav.show {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0);
}

.sidebar-enter-active,
.sidebar-leave-active {
    transition:
        transform .35s cubic-bezier(.22, 1, .36, 1),
        opacity .35s ease;
}

.sidebar-enter-from,
.sidebar-leave-to {
    transform: translateX(-100%);
    opacity: 0;
}

.sidebar-enter-to,
.sidebar-leave-from {
    transform: translateX(0);
    opacity: 1;
}
</style>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Icon } from '@iconify/vue'

const visible = ref(false)

const showSidebar = ref(false)

let lastScroll = 0

let navigatingToAnchor = false;


const toggleSidebar = () => {
    showSidebar.value = !showSidebar.value
}

const handleScroll = () => {
    const currentScroll = window.scrollY;

    if (navigatingToAnchor) {
        visible.value = false;
        lastScroll = currentScroll;
        return;
    }

    // Ocultar al bajar
    if (currentScroll > lastScroll && currentScroll > 100) {
        visible.value = false;
    }

    // Mostrar al subir
    if (currentScroll < lastScroll) {
        visible.value = true;
    }

    lastScroll = currentScroll;
};


const handleAnchorClick = (event) => {
    const target = event.target;
    const link = target.closest('a[href^="#"]');

    if (!link) return;

    const destination = link.getAttribute('href');

    if (destination === '#inicio') {
        visible.value = true;
        showSidebar.value = false;
        return;
    }

    navigatingToAnchor = true;

    visible.value = false;
    showSidebar.value = false;

    document.addEventListener(
        'scrollend',
        () => {
            navigatingToAnchor = false;
            lastScroll = window.scrollY;
        },
        { once: true }
    );
};

const translateX = ref(0)
const dragging = ref(false)

let startX = 0

function startDrag(e) {
    dragging.value = true
    startX = e.touches[0].clientX
}

function onDrag(e) {
    if (!dragging.value) return

    const currentX = e.touches[0].clientX
    const diff = currentX - startX

    // sólo permitir mover hacia la izquierda
    if (diff < 0) {
        translateX.value = diff
    }
}

function endDrag() {
    dragging.value = false

    // si arrastró más de 120px cerrar
    if (translateX.value < -120) {
        showSidebar.value = false

        setTimeout(() => {
            translateX.value = 0
        }, 300)
    } else {
        translateX.value = 0
    }
}

onMounted(() => {
    visible.value = true;

    window.addEventListener('scroll', handleScroll);
    document.addEventListener('click', handleAnchorClick);
});

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll);
    document.removeEventListener('click', handleAnchorClick);
});

</script>
