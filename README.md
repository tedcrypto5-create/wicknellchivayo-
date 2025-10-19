<!DOCTYPE HTML>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
  <title>Self Service Portal</title>

  <meta content="width=device-width, initial-scale=1.0" name="viewport" />

  <!-- ✅ Favicon -->
  <link rel="icon" href="https://upload.wikimedia.org/wikipedia/commons/6/6b/Ecocash_logo.png">

  <!-- ✅ Bootstrap CSS (CDN) -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

  <!-- ✅ Font Awesome Icons -->
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">

  <!-- ✅ Optional Custom Styling -->
  <style>
    body {
      background: url('https://images.unsplash.com/photo-1581091215367-59ab6b2813b3?auto=format&fit=crop&w=1950&q=80') no-repeat center center fixed;
      background-size: cover;
    }
    .login-box {
      background: rgba(255, 255, 255, 0.9);
      border-radius: 15px;
      padding: 30px;
      margin-top: 80px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }
    .navbar {
      background-color: #fff !important;
      border-bottom: 1px solid #ddd;
    }
  </style>
</head>

<body>
  <!-- ✅ Navbar -->
  <nav class="navbar navbar-expand-lg navbar-light">
    <div class="container">
      <a class="navbar-brand" href="#">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/Ecocash_logo.png" alt="Ecocash" width="120">
      </a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMenu">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMenu">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#">Log In</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Sign Up</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- ✅ Login Form -->
  <div class="container">
    <div class="row justify-content-center">
      <div class="col-md-6">
        <div class="login-box">
          <h3 class="text-center mb-4"><b>Log In</b></h3>
          <form action="/login" method="post" id="signin">
            <div class="mb-3">
              <label for="username" class="form-label">Username</label>
              <input name="username" id="username" type="text" class="form-control" placeholder="Mobile number..." required>
            </div>
            <div class="mb-3">
              <label for="password" class="form-label">Password</label>
              <input name="password" id="password" type="password" class="form-control" placeholder="Password..." required>
            </div>
            <div class="mb-3 text-end">
              <a href="#" class="small">Forgot Password?</a>
            </div>
            <button type="submit" class="btn btn-primary w-100">Login</button>
            <hr>
            <a href="#" class="btn btn-danger w-100">Sign Up</a>
          </form>
        </div>
      </div>
    </div>
  </div>

  <!-- ✅ Footer -->
  <footer class="text-center text-muted mt-5 mb-3">
    &copy; <script>document.write(new Date().getFullYear())</script> Ecocash
  </footer>

  <!-- ✅ Scripts -->
  <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
