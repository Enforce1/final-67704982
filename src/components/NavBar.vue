<template>
  <nav class="navbar navbar-expand-lg bg-dark border-bottom border-body text-center" data-bs-theme="dark">
    <div class="container text-center">
      <a class="navbar-brand text-center " href="#"></a>
    
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent"
        aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
          <li class="nav-item dropdown"></li>
          <li class="nav-item text-center">
            <a class="nav-link" href="/employee">Employee</a>
          </li>
          <li class="nav-item text-center">
            <a class="nav-link active" aria-current="page" href="/employee/show"></a>
          </li>
        </ul>
        <form class="d-flex" role="search">
          <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search" />
          <button class="btn btn-outline-success" type="submit">Search</button>
        </form>
      </div>
    </div>
  </nav>
</template>
