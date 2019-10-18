After deployment Asp.NET Core MVC 405 Error on DELETE Action. POST is good.

https://www.ryadel.com/en/error-405-methods-not-allowed-asp-net-core-put-delete-requests/

`<system.webServer>`
  `<modules runAllManagedModulesForAllRequests="false">`
    `<remove name="WebDAVModule" />`
  `</modules>`
`</system.webServer>`