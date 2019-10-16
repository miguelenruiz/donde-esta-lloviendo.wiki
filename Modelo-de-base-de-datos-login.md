Login basado en firebase  

 permitir que los usuarios accedan a nuestra app via  Firebase con FirebaseUI como solución completa de autenticación directa o mediante el SDK de Firebase Authentication para integrar de forma manual uno o más métodos de acceso en la app,
incluyendo en modo de redes sociales  

pasos para crear el login 

Crear  formulario que permita a los usuarios nuevos registrarse en la app mediante su dirección de correo electrónico y una contraseña. Cuando un usuario complete el formulario, valida la dirección de correo electrónico y la contraseña para después pasarlas al método createUserWithEmailAndPassword:

firebase.auth().createUserWithEmailAndPassword(email, password).catch(function(error) {
 
  var errorCode = error.code;
  var errorMessage = error.message;
  
});


Acceso de usuarios existentes
Crear un formulario que les permita a los usuarios existentes acceder con su dirección de correo electrónico y una contraseña. Cuando un usuario complete el formulario, llama al método signInWithEmailAndPassword:

firebase.auth().signInWithEmailAndPassword(email, password).catch(function(error) {
  // Handle Errors here.
  var errorCode = error.code;
  var errorMessage = error.message;
  // ...
});


ejemplo de estructura de BD  no relacional via firebase 
![image](https://user-images.githubusercontent.com/40579242/66963941-a8118280-f03a-11e9-8bc3-0cc5ff27cfa5.png)