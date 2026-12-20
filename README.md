![Mohamed Tamer — Backend .NET Developer](./github-profile-banner.png)

<p align="center">I’m Mohamed Tamer Elbahrawy, a .NET backend developer based in Cairo, Egypt. I build REST APIs with C#, ASP.NET Core, EF Core, and SQL Server.</p>
<p align="center">My work ranges from routing delivery requests between couriers to keeping stock levels in sync with invoices. I also build web applications with ASP.NET Core MVC and Angular.</p>
<p align="center">
  <a href="https://mohamedtamer.vercel.app/"><img src="./assets/portfolio.png" alt="Portfolio" width="107" height="36"></a>
  <a href="https://www.linkedin.com/in/mohamed-tamer-dotnet/"><img src="./assets/linkedin.png" alt="LinkedIn" width="105" height="36"></a>
</p>

<p align="center">
  <img src="./assets/csharp.png" alt="C#" width="63" height="30"> <img src="./assets/aspnet-core.png" alt="ASP.NET Core" width="134" height="30"> <img src="./assets/web-api.png" alt="Web API" width="101" height="30"> <img src="./assets/ef-core.png" alt="EF Core" width="94" height="30"> <img src="./assets/sql-server.png" alt="SQL Server" width="115" height="30">
  <br>
  <img src="./assets/signalr.png" alt="SignalR" width="94" height="30"> <img src="./assets/jwt.png" alt="JWT" width="73" height="30"> <img src="./assets/angular.png" alt="Angular" width="97" height="30"> <img src="./assets/typescript.png" alt="TypeScript" width="113" height="30"> <img src="./assets/docker.png" alt="Docker" width="91" height="30">
</p>

## Featured projects

| [Wasalha](https://github.com/mohamedtamer74/Waslha) | Clinic | MobileFix |
| --- | --- | --- |
| [![Delivery dashboard](./assets/wasalha-dashboard.png)](./assets/wasalha-dashboard.png) | [![Clinic dashboard](./assets/clinic-dashboard.png)](./assets/clinic-dashboard.png) | [![Warehouse dashboard](./assets/mobilefix-dashboard.png)](./assets/mobilefix-dashboard.png) |
| Dispatch and settlement | Appointments and billing | Inventory and invoicing |

Select any screenshot to view it at full size.

### Wasalha · Delivery management platform

**Backend developer** · ASP.NET Core 8 Web API · EF Core · SQL Server · Angular 19

I built the backend that connects merchants, couriers, dispatchers, and accountants. A single order moves from courier assignment to delivery tracking and payment reconciliation.

| Follow an order through the code | What to look for |
| --- | --- |
| [Orders API](https://github.com/mohamedtamer74/Waslha/blob/master/Wasalha.Api/Controllers/Orders/OrdersController.cs) | How the API receives order requests |
| [Order service](https://github.com/mohamedtamer74/Waslha/blob/master/Templete.Application/Services/OrderService/OrderService.cs) | Where the application handles order operations |
| [Order model](https://github.com/mohamedtamer74/Waslha/blob/master/Templete.Domain/Entities/Orders/Order.cs) | How the domain represents an order |
| [Settlements API](https://github.com/mohamedtamer74/Waslha/blob/master/Wasalha.Api/Controllers/Transactions/SettlementsController.cs) | How accounting teams access settlements |

- **Courier dispatch** — When a courier accepts a request, the system assigns them the order. If they decline, it automatically routes the request to another courier.
- **Order tracking** — I implemented delivery tracking, returns, and exchanges. The system keeps a status history and records each delivery and return attempt.
- **Payments** — I built invoicing, wallets, and financial reports. Couriers can collect the full order amount or just the delivery fee, and accountants can review collections and settlements.

[<img src="./assets/view-source-on-github.png" alt="View source on GitHub" width="206" height="36">](https://github.com/mohamedtamer74/Waslha)

---

### Clinic · Multi-clinic management platform

**Freelance full-stack developer** · ASP.NET Core MVC · EF Core · SQL Server · SignalR · Hangfire

I built an Arabic and English platform with separate workspaces for clinic teams and platform administrators.

- **Patient care** — Receptionists can book a time slot or issue a queue number. Family members can share a phone number while keeping separate visit histories and prescriptions.
- **Subscriptions** — I implemented clinic onboarding, monthly and annual plans, and grace periods. SignalR alerts administrators to new requests and subscription changes.
- **Billing** — Clinic teams can record partial payments, issue refunds, audit invoice changes, and export reports to Excel or PDF.

---

### MobileFix · Inventory & invoicing

**Backend contributor** · ASP.NET Core Web API · EF Core · Unit of Work

I linked purchase invoices to stock levels and product prices so a single entry updates both. I also built sales and returns workflows, implemented stock calculations, and contributed to stocktaking for a chain of mobile repair shops.

---

<details>
<summary>How a purchase updates stock and prices</summary>

```mermaid
flowchart LR
    A[Purchase invoice] --> B[Increase warehouse stock]
    A --> C{Price supplied?}
    C -->|Yes| D[Update the supplied price]
    C -->|No| E[Keep the existing price]
```

</details>

### ActiveGym · Gym management

**Independent full-stack developer** · ASP.NET Core MVC

I built tools for coaches to schedule classes, assign workouts and meal plans, and track each member’s progress using exercise logs and InBody measurements.

## Experience

### Backend .NET Developer · El-Mahd Tech Company

*Aug 2024 – Oct 2025*

I developed REST APIs for Wasalha and MobileFix and worked on two other platforms.

- **Restaurant ordering** — I built APIs that select menus by country and apply branch-specific prices and discounts. I secured the React Native app’s endpoints with JWT.
- **Aman** — I developed customer and driver accounts, trip booking and tracking, payment management, and shipment pickup requests.

## Education

### B.Sc. in Mathematics and Computer Science

*2020 – 2024*

**Overall grade** · Very Good  
**Graduation project** · Pet Store (Excellent)
