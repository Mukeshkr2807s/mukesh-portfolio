// Mobile menu
const hamburger = document.querySelector('.hamburger');
const navMenu = document.getElementById('nav-menu');

function setMenu(open) {
    navMenu.classList.toggle('open', open);
    hamburger.setAttribute('aria-expanded', String(open));
    hamburger.setAttribute('aria-label', open ? 'Close menu' : 'Open menu');
}

hamburger.addEventListener('click', () => {
    setMenu(!navMenu.classList.contains('open'));
});

navMenu.querySelectorAll('a').forEach((link) => {
    link.addEventListener('click', () => setMenu(false));
});

document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') setMenu(false);
});

// Highlight the nav link for the section in view
const links = [...navMenu.querySelectorAll('a')];
const sections = links
    .map((a) => document.querySelector(a.getAttribute('href')))
    .filter(Boolean);

const observer = new IntersectionObserver(
    (entries) => {
        entries.forEach((entry) => {
            if (!entry.isIntersecting) return;
            links.forEach((a) => {
                a.classList.toggle('active', a.getAttribute('href') === '#' + entry.target.id);
            });
        });
    },
    { rootMargin: '-40% 0px -55% 0px' }
);
sections.forEach((s) => observer.observe(s));

// If a project screenshot is missing, hide it and show the icon behind it
document.querySelectorAll('.project-media img').forEach((img) => {
    img.addEventListener('error', () => img.remove());
});

// Contact form: opens the visitor's email app with the message filled in
document.getElementById('contactForm').addEventListener('submit', (e) => {
    e.preventDefault();
    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const message = document.getElementById('message').value.trim();

    const subject = encodeURIComponent('Portfolio enquiry from ' + name);
    const body = encodeURIComponent(message + '\n\nFrom: ' + name + ' (' + email + ')');
    window.location.href = 'mailto:mukeshkr2807s@gmail.com?subject=' + subject + '&body=' + body;
});

// Footer year
document.getElementById('year').textContent = new Date().getFullYear();
