// 1. MENU RESPONSIVO (ABRIR E FECHAR NO CELULAR)
const menuToggle = document.getElementById('menu-toggle');
const navMenu = document.getElementById('nav-menu');

if (menuToggle && navMenu) {
    menuToggle.addEventListener('click', () => {
        navMenu.classList.toggle('active');
    });

    document.querySelectorAll('#nav-menu a').forEach(link => {
        link.addEventListener('click', () => {
            navMenu.classList.remove('active');
        });
    });
}

// 2. MUDANÇA NO TOPO AO ROLAR A PÁGINA (EFEITO SCROLL)
const navbar = document.getElementById('navbar');

window.addEventListener('scroll', () => {
    if (navbar) {
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    }
});

// 3. ROLAGEM SUAVE AO CLICAR NOS LINKS INTERNOS
document.querySelectorAll('a[href^="#"]:not([data-whatsapp])').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const targetId = this.getAttribute('href');
        const targetElement = document.querySelector(targetId);
        
        if (targetElement) {
            targetElement.scrollIntoView({
                behavior: 'smooth'
            });
        }
    });
});

// 4. DISPARO DO ORÇAMENTO PERSONALIZADO PARA O WHATSAPP
const botoesInput = document.querySelectorAll('[data-whatsapp]');
const numeroWhats = "00000000000"; 

botoesInput.forEach(botao => {
    botao.addEventListener('click', function(event) {
        event.preventDefault();
        const nomeProduto = this.getAttribute('data-produto');
        const mensagem = `Olá! Gostaria de solicitar um orçamento para o modelo: *${nomeProduto}*.`;
        const mensagemCodificada = encodeURIComponent(mensagem);
        const linkFinal = `https://wa.me/${numeroWhats}?text=${mensagemCodificada}`;
        window.open(linkFinal, '_blank');
    });
});
