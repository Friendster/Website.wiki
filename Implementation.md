We agreed on utilizing the PHP server-side scripting language due to its popularity, extensive community support, flexibility of the language, along with it being the go-to language used within our Web Security classes. 

PHP is geared towards web applications and provides powerful capabilities, such as file modification on the server over the HTTP protocol. However, these advantages can lead to major security vulnerabilities and the compromise of our application. These vulnerabilities and the way we mitigate them are elaborated in the server setup section of this report.

This chapter presents our implementation for the required features along with explanations on how we secured them in the source code.

## Login 

Our application login is the area susceptible to the full range of identified security risks. To properly secure it, we created a login model which sanitizes and validates user input fields. The LoginController fires these methods as shown in *Figure 1A* lines 23, 24. 
Furthermore, the implementation of Google reCaptcha requires it’s own separate validation to be performed (line 26). Once email, password and reCaptcha have been validated, we verify the credentials against the database in line 30. Finally we allow the user to be redirected to their profile in line 34.
```php
    public function onLogin() {
        global $session;
        if (isset($_POST["login"]) && $_POST["token"] == $session->get(Session::TOKEN)) {

            $this->model->setEmail($_POST["email"]);
            $this->model->setPassword($_POST["password"]);

            $is_user_valid = $this->model->validateEmail();
            $is_pass_valid = $this->model->validatePassword();
            $is_recaptcha_valid = $this->model->validateRecaptcha($_POST["g-recaptcha-response"]);

            // If user input is ok so far then QUERY db
            if ($is_user_valid && $is_pass_valid && $is_recaptcha_valid) {
                $is_correct_credentials = $this->model->verifyLogin();

                if ($is_correct_credentials) {
                    $profile = $this->model->getProfile();
                    $session->login($profile);
                }
            }

        }
    }
```
_Figure 1A: LoginController.php_

### reCaptcha 

To eliminate the threat of having our application susceptible to brute-force, spam, abuse, and to negate possible bot attacks, we implemented Google reCaptcha into our login functionality. Google reCaptcha requires its own validation test, which is usually a series of picture-selection challenges, to be passed for it to give a success response. Our application does not allow the user to login, even with the correct credentials, without the reCaptcha validation.

### Sessions 

The login method called in *Figure 1A* line 34 makes great use of sessions. In order to avoid development bugs and generally have a better code structure we avoided using the global $_SESSION object directly. Instead we encapsulated it using a SessionManager class that provides getter and setter methods. Moreover, we defined a set of accepted properties using an abstract Session class. Its usage can be seen in *Figure 1B* in lines 53-57. This centralized approach was advantageous because we easily tracked which session objects were initialized.
```PHP
    public function login($profile) {
        $this->set(Session::ID, $profile->id);
        $this->set(Session::NAME, $profile->name);
        $this->set(Session::EMAIL, $profile->email);
        $this->set(Session::PROFILE_PICTIRE_NAME, $profile->profile_picture_name);

        RouteManager::navigate();
    }
```
_Figure 1B: SessionManager.php - Login_

As far as destruction of session goes, in our application sessions are destroyed after 10 minutes of inactivity and upon closing of our application. As for the session regeneration, we make sure to do it every 5 minutes.

### CSRF Tokens

In order to protect against CSRF we have included hidden field with a randomly generated token in each of our forms. This token validates that each request was made by the user.

Below we can see the token being set from our Session Manager in a hidden field:

```PHP
    <input type="hidden" name="token" value="'.$session->get(Session::TOKEN).'">
```
Then when we receive the request in the login, we verify that the token sent by the from matches the one in the user session:

```PHP
    if (isset($_POST["login"]) && $_POST["token"] == $session->get(Session::TOKEN))
```
## Register 

Before users can be added to the database, we make sure that the user input data meets the requirements we have set for creation. Since this process is similar to the one presented in the login, this section will present in more depth validation and password hashing.

### Validation Handler 

We have had to validate similar fields on both register and login. Therefore, we built a common utility called Validation Handler which has methods for email and password validation. 
In *Figure 2A* we can see the latter. The goal of this method is to make sure that the password is at least 8 characters long, contains at least 1 number, 1 capital letter and 1 lowercase letter.

```PHP
    public static function validatePassword($password) {
        $error = ValidationManager::validateRequired($password);

        if (!ValidationManager::isValid($error)) {}
        elseif(strlen($password) < '8') {
            $error = 'must contain at least 8 characters!';
        } elseif (!preg_match('#[0-9]+#', $password)) {
            $error = 'must contain at least 1 number!';
        } elseif (!preg_match('#[A-Z]+#', $password)) {
            $error = 'must contain at least 1 capital letter!';
        } elseif (!preg_match('#[a-z]+#', $password)) {
            $error = 'must contain at least 1 lowercase letter!';
        }

        return $error;
    }
```
_Figure 2A: ValidationHandler.php - Password Validation_

### Hashing 

After a user has successfully covered the registration requirements, the password they created undergoes the hashing process before it is passed along for insertion into our database.

```PHP
    public function registerUser() {
        $options = [
            'cost' => 11
        ];
        $hashed_pw = base64_encode(password_hash($this->password, PASSWORD_BCRYPT, $options));
        Database::createUser($this->email, $hashed_pw);
        $user_id = Database::getUser($this->email)->id;
        return $user_id;
    }
```
_Figure 2B: RegisterController.php  - Password Hash_

As seen in line 34 in the *Figure 2B*, we have selected the BCrypt hashing algorithm, with the rounds (cost) set to 11. This will take the initial user password, hash it, then return its hash. 

The hashed password gets passed along as a parameter in line 35, which now allows for the user to be added to the database.

## Profile upload 

Since uploaded content poses a major risk in applications we based the implementation of profile upload on the defense in depth principle by applying several layers of security.

The first layer of security is a series of validation checks such as maximum file size is not exceeded, file is an image and file has one of the allowed formats JPG, JPEG, PNG and GIF. The snippet in *Figure 3A* shows an example of validating the file size by allowing only files not exceeding 5MB.
```PHP
        // Check file size
        if ($is_valid && $file["size"] > 500000) {
            $this->setErrorUpload("Sorry, your file is too large. ");
            $is_valid = false;
        }
```
_Figure 3A: ProfileModel.php - Validating File Size_ 

*Figure 3B* shows how validated files are uploaded on the server (line 50). Notice that in line 48 we specify the name of a dedicated uploads folder outside the source code. Once a file is successfully uploaded we edit the permissions in lines 52 and 53. The 0644 bit flag is a mode that denies access to executing files. Only read access is given, except for the owner who can also write the file.

```PHP
    public static function uploadImage($file, $file_name)
    {
        $target_file = "../../uploads/" . $file_name;

        if (move_uploaded_file($file, $target_file)) {
            // If we successfully move file, then edit permissions
            $no_exec_mode = 0644;
            chmod($target_file, $no_exec_mode);
            return true;
        } else {
            return false;
        }
    }
```

_Figure 3B: ImageManager.php - Uploading An Image_

### Using Encryption Manager 

In order to prevent users from guessing files on the server we generated random file names the first time a user uploads a picture. *Figure 3C* illustrates how we do this in lines 27 and 28 by using the EncryptionManager to generate a random name.

```PHP
        $file_name = ($session->get(Session::PROFILE_PICTIRE_NAME) == null)
            ? EncryptionManager::generateNameFromIv() . $session->get(Session::ID) . "." . $image_file_type
            : $session->get(Session::PROFILE_PICTIRE_NAME);
```
_Figure 3C: ProfileModel.php - Generating Random Filename_

Moreover, for each session the server encrypts image names which are inside URLs. This way accessing an image by typing the its server name in the url is impossible. Lines 93, 94 in * Figure 3D* show how we decrypt and urlencode the image name.

```PHP
        $iv = $session->get(Session::IV);
        $encrypted_img_name = urlencode(EncryptionManager::encrypt($img_name, $iv));
```

_Figure 3D: ProfileModel.php - Encrypting Filename_

The reverse process is shown in *Figure 3E*.

```PHP
        $iv = $session->get(Session::IV);
        $file_name = urldecode(EncryptionManager::decrypt($file, $iv));
```
_Figure 3E: ImageHandler.php - Decrypting Filename_

For the encryption we used openssl_encrypt and openssl_decrypt with the AES-246-CBC algorithm.

### Serving images 

In order to securely display the uploaded profile image we had to deny direct file access via HTTP. Instead we served images using a script shown in *Figure 3F*. In line 16, 17 we extract and sanitize the file name. Afterwards, we check that the file has one of the image types selected in line 25. Finally, we use the binary safe read method to build and return the contents of the image (lines 29-35). 

```PHP
    public static function serveImage($file)
    {
        global $session;

        $iv = $session->get(Session::IV);
        $file_name = urldecode(EncryptionManager::decrypt($file, $iv));
        $file_name = ImageManager::sanitizeImageName($file_name);
        $target_file = "../../uploads/" . $file_name;

        $finfo = finfo_open(FILEINFO_MIME_TYPE);
        header("Content-type: " . finfo_file($finfo, $target_file));
        finfo_close($finfo);

        $handle = fopen($target_file, "r");
        $allowedTypes = array(IMAGETYPE_PNG, IMAGETYPE_JPEG, IMAGETYPE_GIF);
        $detectedType = exif_imagetype($target_file);
        $error = !in_array($detectedType, $allowedTypes);
        if (!$error) {
            $contents = '';
            while (!feof($handle)) {
                $contents .= fread($handle, 8192);
            }
            return $contents;
        }
    }
```

_Figure 3F:ImageHandler.php - Serving An Image_

## Managing post

The requirement of managing posts was especially vulnerable to the risks of SQL injection, XSS and CSFR. To properly secure all CRUD operations on the post resource we utilized several techniques.

### Prepared statements

We ensured that all our queries and database interactions were done through prepared statements. This was necessary for preventing SQL Injection attacks.  Figure 4A shows the usage of a prepared statement during the creation of a new post.

```PHP
    public static function createPost($user_id, $content)
    {
        // Connect to db
        $conn = Database::connectToDatabase();

        // Define sql
        $sql = "INSERT INTO `post` (`user_id`, `content`) VALUES (?,?)";

        // Prepare statemet
        if ($stmt = $conn->prepare($sql)) {

            // Bind user parameter
            $stmt->bind_param('is', $user_id, $content);

            // Execute query
            $stmt->execute();
```
_Figure 4A: Database.php - Create A Post_

### Input sanitization

Since our application featured a post creation, any user input had to be correctly displayed without putting the application to risk. In order to secure XSS vulnerabilities we used htmlentities method as illustrated in *Figure 4B*.

```PHP
    public function getContent() {
        return htmlentities($this->content);
    }
```

_Figure 4B: Post.php - Get Content_