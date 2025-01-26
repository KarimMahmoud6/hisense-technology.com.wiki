/* General Styles */

body {
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    color: #333;
}

/* Navbar */
.navbar {
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.navbar-brand img {
    max-height: 50px;
}

/* Hero Section */
.hero-section {
    background: url('image/hero-banner.png') no-repeat center center/cover;
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
        color: white;
    }


.hero-section h1 {
    font-size: 4rem;
    font-weight: bold;
    margin-bottom: 20px;
}

.hero-section .btn {
    font-size: 1.2rem;
    padding: 10px 30px;
    background-color: #007bff;
    border: none;
    color: white;
    border-radius: 5px;
}

.hero-section .btn:hover {
    background-color: #0056b3;
}

/* About Section */
#about {
    background-color: #f8f9fa;
    padding: 50px 20px;
}

#about h2 {
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: 20px;
}

#about p {
    text-align: justify;
    font-size: 1.1rem;
    margin: 0 auto;
    max-width: 800px;
}

/* Products Section */
#products {
    padding: 50px 20px;
}

#products .card {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    border: none;
    border-radius: 10px;
}

#products .card:hover {
    transform: scale(1.05);
    transition: all 0.3s ease-in-out;
}

#products .card-title {
    font-weight: bold;
}

/* Partners Section */
.partners img {

    max-width: 150px;
    margin: 10px;
    transition: transform 0.3s;
}

.partners  img:hover {
    transform: scale(1.1);
}

/* Call-to-Action Section */
.cta-section {
    background-color: #007bff;
    color: white;
    text-align: center;
    padding: 40px 20px;
}

.cta-section h2 {
    font-size: 2rem;
    margin-bottom: 20px;
}

.cta-section .btn {
    background-color: white;
    color: #007bff;
    font-size: 1.2rem;
    padding: 10px 30px;
    border-radius: 5px;
    text-transform: uppercase;
    font-weight: bold;
}/* General Styles */

body {
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    color: #333;
}

/* Navbar */
.navbar {
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.navbar-brand img {
    max-height: 50px;
}

/* Hero Section */
.hero-section {
    background: url('image/hero-banner.png') no-repeat center center/cover;
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
}

.cta-section .btn:hover {
    background-color: #0056b3;
    color: white;
}

/* Contact Section */
#contact {
    padding: 50px 20px;
}

#contact h2 {
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: 30px;
}

#contact form .form-control {
    border-radius: 5px;
    box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.1);
}

#contact form .btn {
    background-color: #007bff;
    border: none;
    color: white;
    font-size: 1.1rem;
    padding: 10px 20px;
    border-radius: 5px;
}

#contact form .btn:hover {
    background-color: #0056b3;
}

/* Footer */
footer {
    background-color: #343a40;
    color: white;
    padding: 20px 0;
    text-align: center;
}

footer p {
    margin: 0;
    font-size: 0.9rem;
}

/* Responsive Design */
@media (max-width: 768px) {
    .hero-section h1 {
        font-size: 3rem;
    }

    .hero-section .btn {
        font-size: 1rem;
        padding: 8px 20px;
    }

    #about p {
        font-size: 1rem;
    }

    #contact h2 {
        font-size: 2rem;
    }
}
