// Função para o botão de Agendar Consulta
function agendarConsulta() {
        alert("Que incrível que você quer dar esse passo! ✨\nVocê será redirecionada para o nosso WhatsApp para montar seu plano focado em hipertrofia e definição.");
}

// Animação de surgimento ao rolar a página (Scroll Reveal simples)
document.addEventListener("DOMContentLoaded", function() {
        const cards = document.querySelectorAll('.card, .alimento-item');

            const observer = new IntersectionObserver((entries) => {
                        entries.forEach(entry => {
                                        if (entry.isIntersecting) {
                                                            entry.target.style.opacity = 1;
                                                                            entry.target.style.transform = 'translateY(0)';
                                        }
                        });
            }, { threshold: 0.1 });

                cards.forEach(card => {
                            card.style.opacity = 0;
                                    card.style.transform = 'translateY(20px)';
                                            card.style.transition = 'all 0.6s ease-out'; 
                                                    observer.observe(card);
                });
});

                
                                        