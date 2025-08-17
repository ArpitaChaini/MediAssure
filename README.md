# MediAssure: Hospital Discovery & Appointment Booking Platform

MediAssure is a web application designed to simplify the process of finding specialized medical care. Users can search for hospitals based on medical departments, view detailed information, check appointment availability, and book appointments directly through the platform.

# Key Features

* User Authentication: Secure user registration and login system for patients.
* Specialty-Based Search: Browse and filter hospitals by medical specialties like Dermatology, Neurology, Cardiology, and more.
* Detailed Hospital Profiles: View comprehensive details for each hospital, including services offered, appointment availability, and estimated costs.
* Interactive Mapping: Integrated Google Maps to show the exact location of hospitals for easy navigation.
* Appointment Booking System: A streamlined process for users to book appointments at their chosen hospital.
* Dynamic Cart System: Users can manage their selected appointments in a cart before finalizing the booking.

# Technologies Used

* Backend: Python, Django
* Frontend: HTML, CSS, JavaScript, Bootstrap
* Database: SQLite3
* APIs: Razorpay for payments, Google Maps for location services.

# Setup and Installation

To run this project on your local machine, follow these steps:

1.  Clone the Repository
    bash
    git clone [https://github.com/ArpitaChaini/MediAssure.git](https://github.com/ArpitaChaini/MediAssure.git)
    cd MediAssure
    

2.  Create and Activate a Virtual Environment
    bash
    # For Windows
    python -m venv venv
    venv\Scripts\activate
    

3.  Install Dependencies
    (Note: You must have a requirements.txt file in your project for this step.)
    bash
    pip install -r requirements.txt
    

4.  Apply Database Migrations
    bash
    python manage.py migrate
    

5.  Create a Superuser
    bash
    python manage.py createsuperuser
    

6.  Run the Development Server
    bash
    python manage.py runserver
    
    The application will be available at http://127.0.0.1:8000/.
