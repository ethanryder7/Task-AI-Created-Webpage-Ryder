# Task-AI-Created-Webpage-Ryder
Copilot AI Website: Email Preference Website

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Email Preferences</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <!-- Bootstrap CSS CDN -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body {
      background: #F8F9FA;
    }
    .preferences-card {
      max-width: 540px;
      border-radius: 1rem;
      background: #fff;
      border: 1px solid #E0E0E0;
      box-shadow: 0 4px 24px rgba(35, 78, 112, 0.07);
    }
    .card-title {
      font-size: 2rem;
      font-weight: 600;
      color: #234E70;
    }
    .tooltip-icon {
      color: #4CAF50;
      margin-left: 0.3rem;
      cursor: pointer;
      font-size: 1rem;
      vertical-align: middle;
    }
    /* Fade-in animation for card and alert */
    .fade-in {
      opacity: 0;
      transform: translateY(20px);
      transition: opacity 0.6s ease, transform 0.6s cubic-bezier(.23,1.01,.32,1);
    }
    .fade-in.show {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>
  <div class="container py-5">
    <div class="card preferences-card fade-in mx-auto">
      <div class="card-body px-4 py-4">
        <h2 class="card-title text-center mb-2" id="emailPrefsHeading">Email Preferences</h2>
        <p class="text-center mb-4 text-muted">
          Choose the types of emails you’d like to receive from us.
        </p>
        <div id="alert-container"></div>
        <form>
          <div class="d-flex justify-content-end gap-2 mb-3 btn-group" role="group" aria-label="Selection controls">
            <button type="button" id="selectAllBtn" class="btn btn-outline-primary btn-sm" aria-label="Select all preferences">Select All</button>
            <button type="button" id="deselectAllBtn" class="btn btn-outline-secondary btn-sm" aria-label="Deselect all preferences">Deselect All</button>
          </div>
          <div role="group" aria-labelledby="emailPrefsHeading">
            <div class="form-check mb-3">
              <input class="form-check-input email-pref-checkbox" type="checkbox" id="criticalAlerts" aria-describedby="criticalHelp">
              <label class="form-check-label" for="criticalAlerts">
                Critical alerts and notifications about your tax return
                <span class="tooltip-icon" tabindex="0" data-bs-toggle="tooltip" data-bs-placement="right" title="Get urgent updates about issues, status, or actions required for your tax return.">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-info-circle" viewBox="0 0 16 16">
                    <path d="M8 15A7 7 0 1 0 8 1a7 7 0 0 0 0 14zm0 1A8 8 0 1 1 8 0a8 8 0 0 1 0 16z"/>
                    <path d="m8.93 6.588-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38zM8 5.5c.535 0 .954-.462.9-.995C8.921 4.01 8.5 3.5 8 3.5s-.921.51-.9 1.005c-.054.533.365.995.9.995z"/>
                  </svg>
                </span>
              </label>
              <small id="criticalHelp" class="form-text text-muted">
                Highly recommended to stay updated on your return status.
              </small>
            </div>
            <div class="form-check mb-3">
              <input class="form-check-input email-pref-checkbox" type="checkbox" id="specialOffers" aria-describedby="offersHelp">
              <label class="form-check-label" for="specialOffers">
                Information about special offers for tax services
                <span class="tooltip-icon" tabindex="0" data-bs-toggle="tooltip" data-bs-placement="right" title="Receive promotions, discounts, or special deals for tax-related services.">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-info-circle" viewBox="0 0 16 16">
                    <path d="M8 15A7 7 0 1 0 8 1a7 7 0 0 0 0 14zm0 1A8 8 0 1 1 8 0a8 8 0 0 1 0 16z"/>
                    <path d="m8.93 6.588-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38zM8 5.5c.535 0 .954-.462.9-.995C8.921 4.01 8.5 3.5 8 3.5s-.921.51-.9 1.005c-.054.533.365.995.9.995z"/>
                  </svg>
                </span>
              </label>
              <small id="offersHelp" class="form-text text-muted">
                Occasional deals and discounts on tax preparation.
              </small>
            </div>
            <div class="form-check mb-3">
              <input class="form-check-input email-pref-checkbox" type="checkbox" id="irsNotifications" aria-describedby="irsHelp">
              <label class="form-check-label" for="irsNotifications">
                Receive notifications of IRS changes and deadlines
                <span class="tooltip-icon" tabindex="0" data-bs-toggle="tooltip" data-bs-placement="right" title="Get notified about IRS policy updates, new requirements, and important deadlines.">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-info-circle" viewBox="0 0 16 16">
                    <path d="M8 15A7 7 0 1 0 8 1a7 7 0 0 0 0 14zm0 1A8 8 0 1 1 8 0a8 8 0 0 1 0 16z"/>
                    <path d="m8.93 6.588-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38zM8 5.5c.535 0 .954-.462.9-.995C8.921 4.01 8.5 3.5 8 3.5s-.921.51-.9 1.005c-.054.533.365.995.9.995z"/>
                  </svg>
                </span>
              </label>
              <small id="irsHelp" class="form-text text-muted">
                Important for staying compliant with IRS requirements.
              </small>
            </div>
            <div class="form-check mb-4">
              <input class="form-check-input email-pref-checkbox" type="checkbox" id="newsletter" aria-describedby="newsletterHelp">
              <label class="form-check-label" for="newsletter">
                Learn from monthly tax newsletter with tax news and tips
                <span class="tooltip-icon" tabindex="0" data-bs-toggle="tooltip" data-bs-placement="right" title="Monthly newsletter featuring tax tips, news, and best practices.">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-info-circle" viewBox="0 0 16 16">
                    <path d="M8 15A7 7 0 1 0 8 1a7 7 0 0 0 0 14zm0 1A8 8 0 1 1 8 0a8 8 0 0 1 0 16z"/>
                    <path d="m8.93 6.588-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38-2.29.287-.082.38.45.083c.294.07.352.176.288.469l-.738 3.468c-.194.897.105 1.319.808 1.319.545 0 .875-.252 1.02-.797l.088-.416c.066-.3.183-.426.465-.457l.088-.008.082-.38zM8 5.5c.535 0 .954-.462.9-.995C8.921 4.01 8.5 3.5 8 3.5s-.921.51-.9 1.005c-.054.533.365.995.9.995z"/>
                  </svg>
                </span>
              </label>
              <small id="newsletterHelp" class="form-text text-muted">
                Monthly email with helpful tax news and advice.
              </small>
            </div>
          </div>
          <div class="d-flex justify-content-end">
            <button type="submit" class="btn btn-success px-4" aria-label="Save selected email preferences">Save Preferences</button>
          </div>
        </form>
        <div class="text-muted text-center mt-4" style="font-size:.97rem;">
          We respect your privacy. Read our <a href="#" class="text-decoration-underline" style="color:#234E70;">Privacy Policy</a>.
        </div>
      </div>
    </div>
  </div>
  <!-- Bootstrap JS CDN (required for tooltips and alerts) -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
  <script>
    // Animate card on load
    document.addEventListener('DOMContentLoaded', function () {
      setTimeout(() => {
        document.querySelector('.preferences-card').classList.add('show');
      }, 100);

      // Enable all tooltips
      var tooltipTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="tooltip"]'))
      tooltipTriggerList.forEach(function (tooltipTriggerEl) {
        new bootstrap.Tooltip(tooltipTriggerEl)
      })
    });

    // Select/Deselect All Feature
    document.getElementById('selectAllBtn').addEventListener('click', function() {
      document.querySelectorAll('.email-pref-checkbox').forEach(cb => cb.checked = true);
    });
    document.getElementById('deselectAllBtn').addEventListener('click', function() {
      document.querySelectorAll('.email-pref-checkbox').forEach(cb => cb.checked = false);
    });

    // Show a Bootstrap alert with fade-in animation when preferences are saved
    document.querySelector('form').addEventListener('submit', function(e) {
      e.preventDefault();

      const alertContainer = document.getElementById('alert-container');
      alertContainer.innerHTML = `
        <div class="alert alert-success alert-dismissible mt-3 fade-in" role="alert" id="saveAlert">
          <strong>Preferences saved!</strong> Your email preferences have been updated.
          <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
      `;
      setTimeout(() => {
        document.getElementById('saveAlert').classList.add('show');
      }, 10);
    });
  </script>
</body>
</html>
