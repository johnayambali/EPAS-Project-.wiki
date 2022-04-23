# Frontend
The frontend of the EPAS mainly utilizes django templates, which combine a number of different components including HTML, Python, Bootstrap and CSS.

## Templates
Django templates are used to display the front end of an application. They are text files that can be saved as HTML, XML, CSV, etc.. The EPAS project saves it's templates as HTML files. Templates allow the user to code with HTML dynamically. It combines the static component of HTML with special syntax for the dynamic components. These templates are then written using Django template language.

For more information about Django Templates, please click [here](https://docs.djangoproject.com/en/4.0/topics/templates/).

### Django template language
Templates in Django are written using Django template language. Django template language is added to the HTML in a template to incorporate dynamic functionality. With Django template language the user can use variables, which will be replaced with values during run time. There are also tags which can be used to control the logic of the template. 

Django template language can also be used to indicate template inheritance. EPAS' [base.html](https://github.com/johnayambali/EPAS-Project-/blob/81a77143ed0bdd7c3a38a2d475609ac0650772f8/epas/projectListing/templates/projectListing/base.html) utilizes template inheritance, and serves as a base page layout that many other pages then base themselves upon.

For more information about Django Template Language and for some visual examples click [here](https://docs.djangoproject.com/en/4.0/ref/templates/language/).

## Style

### Bootstrap
EPAS currently utilizes bootstrap for the style of the application. 

For more information on Bootstrap, and to see examples of what can be done, please click [here](https://getbootstrap.com).

### CSS
Currently there is no customized CSS for EPAS, however any future custom CSS can be added in [main.css](https://github.com/johnayambali/EPAS-Project-/blob/81a77143ed0bdd7c3a38a2d475609ac0650772f8/epas/projectListing/static/projectListing/main.css).