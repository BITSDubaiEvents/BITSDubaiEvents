

<div align="center">
	<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-website/main/public/bsf-logo.png" alt="BSF Logo" width="120" />
	<h1>BITS Sports Festival (BSF) Master Workspace</h1>
	<p><b>All codebases for the BSF platform: Website, Backend API, and Admin Dashboard</b></p>
	<br>
	<a href="https://bsf.bitsdubaievents.com"><img src="https://img.shields.io/badge/Website-Live-green?style=for-the-badge" alt="Website"/></a>
	<a href="https://bsf-admin.bitsdubaievents.com"><img src="https://img.shields.io/badge/Admin%20Dashboard-Live-blue?style=for-the-badge" alt="Admin Dashboard"/></a>
	<a href="https://bsf-server-api.vercel.app"><img src="https://img.shields.io/badge/Backend%20API-Live-purple?style=for-the-badge" alt="Backend API"/></a>
</div>

---

<details open>
<summary><b>Table of Contents</b></summary>

1. [Technical Leadership 2025](#technical-leadership-2025)
2. [Live Deployments](#live-deployments)
3. [Project Structure & Tech Stack](#project-structure--tech-stack)
4. [Quick Start](#quick-start)
5. [Contributors](#contributors)
6. [Contributing](#contributing)
7. [Documentation](#documentation)
8. [License](#license)
</details>

---

---


<hr>

## Technical Leadership 2025

<div align="center">
	<table>
		<tr>
			<td align="center">
				<a href="https://github.com/BRoliix">
					<img src="https://avatars.githubusercontent.com/u/100233341?v=4" width="120" style="border-radius:50%" alt="Rohil Sagar"/>
					<br><b>Rohil Sagar</b>
				</a>
				<br>Technical Lead, BSF 2025
			</td>
			<td align="center">
				<a href="https://github.com/Manavarya09">
					<img src="https://avatars.githubusercontent.com/u/105055257?v=4" width="120" style="border-radius:50%" alt="Manav Arya Singh"/>
					<br><b>Manav Arya Singh</b>
				</a>
				<br>Technical Co-Lead, BSF 2025
			</td>
		</tr>
	</table>
</div>

---


<hr>

## Live Deployments

- **Website:** [bsf.bitsdubaievents.com](https://bsf.bitsdubaievents.com)
- **Admin Dashboard:** [bsf-admin.bitsdubaievents.com](https://bsf-admin.bitsdubaievents.com/)
- **Backend API:** [bsf-server-api.vercel.app](https://bsf-server-api.vercel.app/)

---


<hr>

## Project Structure & Tech Stack

<details>
<summary><b>Frontend — bsf-website</b></summary>

<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-website/main/public/tech-stack-frontend.gif" alt="Frontend Tech Stack" width="400"/>

<br>
<img src="pics/Screenshot 2025-11-13 at 8.22.22 PM.png" alt="BSF Website Screenshot" width="600"/>

<blockquote>
<b>Key Features:</b>
<ul>
	<li>Dynamic registration forms</li>
	<li>Responsive UI</li>
	<li>Animations & transitions</li>
	<li>Multi-language support</li>
	<li>Modern design with Tailwind CSS</li>
</ul>
</blockquote>

- **Live:** [bsf.bitsdubaievents.com](https://bsf.bitsdubaievents.com)
- **Repo:** [bsf-website](https://github.com/BITSDubaiEvents/bsf-website)
- **Tech Stack:**
	- Next.js (React)
	- Tailwind CSS
	- Framer Motion
	- Lucide React
	- GSAP
	- i18next
	- PocketBase (client)

<br>
<b>Frontend Flow Chart:</b>
<br>
<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-website/main/public/frontend-flowchart.png" alt="Frontend Flow Chart" width="600"/>

</details>

<details>
<summary><b>Backend — bsf-server</b></summary>

<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-server/main/public/tech-stack-backend.gif" alt="Backend Tech Stack" width="400"/>

<blockquote>
<b>Key Features:</b>
<ul>
	<li>Multi-category registration (Visitor, Player, School/University)</li>
	<li>Comprehensive input validation</li>
	<li>Rate limiting & security</li>
	<li>Serverless architecture (Netlify Functions)</li>
	<li>Real-time PocketBase database</li>
</ul>
</blockquote>

- **Live:** [bsf-server-api.vercel.app](https://bsf-server-api.vercel.app/)
- **Repo:** [bsf-server](https://github.com/BITSDubaiEvents/bsf-server)
- **Tech Stack:**
	- Node.js (Express)
	- PocketBase (database)
	- Helmet, CORS, Rate Limiting
	- Netlify Functions (serverless)
	- dotenv, Nodemailer, PDFKit, QRCode

<br>
<b>Backend Flow Chart:</b>
<br>
<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-server/main/public/backend-flowchart.png" alt="Backend Flow Chart" width="600"/>

</details>

<details>
<summary><b>Admin — bsf-admin</b></summary>

<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-admin/main/public/tech-stack-admin.gif" alt="Admin Tech Stack" width="400"/>

<br>
<img src="pics/Screenshot 2025-11-13 at 8.22.03 PM.png" alt="Admin Dashboard Screenshot" width="600"/>

<blockquote>
<b>Key Features:</b>
<ul>
	<li>Admin dashboard for event management</li>
	<li>QR scanner for check-in</li>
	<li>Analytics and reporting</li>
	<li>Modern UI with Radix and Tailwind</li>
</ul>
</blockquote>

- **Live:** [bsf-admin.bitsdubaievents.com](https://bsf-admin.bitsdubaievents.com/)
- **Repo:** [bsf-admin](https://github.com/BITSDubaiEvents/bsf-admin)
- **Tech Stack:**
	- Next.js (React)
	- Radix UI
	- React Hook Form
	- Tailwind CSS
	- Vercel Analytics

<br>
<b>Admin Flow Chart:</b>
<br>
<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-admin/main/public/admin-flowchart.png" alt="Admin Flow Chart" width="600"/>

</details>

---


<hr>

## Quick Start

```bash
# Install dependencies for all projects
cd frontend && npm install
cd ../backend && npm install
cd ../admin && npm install

# Start development servers (see each repo for details)
npm run dev
```

---


<hr>

## Contributors

> View the contributor graph for each repo on GitHub:
- [bsf-website contributors](https://github.com/BITSDubaiEvents/bsf-website/graphs/contributors)
- [bsf-server contributors](https://github.com/BITSDubaiEvents/bsf-server/graphs/contributors)
- [bsf-admin contributors](https://github.com/BITSDubaiEvents/bsf-admin/graphs/contributors)

---


<hr>

## Contributing

1. Fork the relevant repository
2. Create a feature branch
3. Submit a pull request

For issues, use the GitHub Issues tab in the respective repo.

---


<hr>

## Documentation

Each project contains its own README with setup, usage, and deployment instructions. Please refer to those for details.

---


<hr>

## License

This workspace is licensed under the MIT License. See the LICENSE file for details.

> This monorepo contains all codebases for the BITS Sports Festival (BSF) platform: the public website, backend API, and admin dashboard.

---

## 🌐 Live Deployments

- **Website:** [bsf.bitsdubaievents.com](https://bsf.bitsdubaievents.com)
- **Admin Dashboard:** [bsf-admin.bitsdubaievents.com](https://bsf-admin.bitsdubaievents.com/)
- **Backend API:** [bsf-server-api.vercel.app](https://bsf-server-api.vercel.app/)

---

## 📁 Project Structure & Tech Stack

### 1. `frontend/` — [bsf-website](https://github.com/BITSDubaiEvents/bsf-website)
- **Live:** [bsf.bitsdubaievents.com](https://bsf.bitsdubaievents.com)
- **Tech Stack:**
	- Next.js (React)
	- Tailwind CSS
	- Framer Motion
	- Lucide React
	- GSAP
	- i18next
	- PocketBase (client)
- **Main Features:** Dynamic registration forms, responsive UI, animations, multi-language support.

### 2. `backend/` — [bsf-server](https://github.com/BITSDubaiEvents/bsf-server)
- **Live:** [bsf-server-api.vercel.app](https://bsf-server-api.vercel.app/)
- **Tech Stack:**
	- Node.js (Express)
	- PocketBase (database)
	- Helmet, CORS, Rate Limiting
	- Netlify Functions (serverless)
	- dotenv, Nodemailer, PDFKit, QRCode
- **Main Features:** Multi-category registration, validation, error handling, API endpoints, admin interface.

### 3. `admin/` — [bsf-admin](https://github.com/BITSDubaiEvents/bsf-admin)
- **Live:** [bsf-admin.bitsdubaievents.com](https://bsf-admin.bitsdubaievents.com/)
- **Tech Stack:**

	<div align="center">
		<img src="https://raw.githubusercontent.com/BITSDubaiEvents/bsf-website/main/public/bsf-logo.png" alt="BSF Logo" width="120" />
  
		<h1>🏆 BITS Sports Festival (BSF) Master Workspace</h1>
		<p><b>All codebases for the BSF platform: Website, Backend API, and Admin Dashboard</b></p>
		<br>
		<a href="https://bsf.bitsdubaievents.com"><img src="https://img.shields.io/badge/Website-Live-green?style=for-the-badge" alt="Website"/></a>
		<a href="https://bsf-admin.bitsdubaievents.com"><img src="https://img.shields.io/badge/Admin%20Dashboard-Live-blue?style=for-the-badge" alt="Admin Dashboard"/></a>
		<a href="https://bsf-server-api.vercel.app"><img src="https://img.shields.io/badge/Backend%20API-Live-purple?style=for-the-badge" alt="Backend API"/></a>
	</div>

	---

	## � Technical Leadership 2025

	<div align="center">
		<table>
			<tr>
				<td align="center">
					<a href="https://github.com/BRoliix">
						<img src="https://avatars.githubusercontent.com/u/100233341?v=4" width="120" style="border-radius:50%" alt="Rohil Sagar"/>
						<br><b>Rohil Sagar</b>
					</a>
					<br>Technical Lead, BSF 2025
				</td>
				<td align="center">
					<a href="https://github.com/Manavarya09">
						<img src="https://avatars.githubusercontent.com/u/105055257?v=4" width="120" style="border-radius:50%" alt="Manav Arya Singh"/>
						<br><b>Manav Arya Singh</b>
					</a>
					<br>Technical Co-Lead, BSF 2025
				</td>
			</tr>
		</table>
	</div>

	---

	## 🌐 Live Deployments

	- **Website:** [bsf.bitsdubaievents.com](https://bsf.bitsdubaievents.com)
	- **Admin Dashboard:** [bsf-admin.bitsdubaievents.com](https://bsf-admin.bitsdubaievents.com/)
	- **Backend API:** [bsf-server-api.vercel.app](https://bsf-server-api.vercel.app/)

	---

	## 📁 Project Structure & Tech Stack

	<details>
	<summary><b>Frontend — bsf-website</b></summary>

	- **Live:** [bsf.bitsdubaievents.com](https://bsf.bitsdubaievents.com)
	- **Repo:** [bsf-website](https://github.com/BITSDubaiEvents/bsf-website)
	- **Tech Stack:**
		- Next.js (React)
		- Tailwind CSS
		- Framer Motion
		- Lucide React
		- GSAP
		- i18next
		- PocketBase (client)
	- **Features:** Dynamic registration forms, responsive UI, animations, multi-language support.

	</details>

	<details>
	<summary><b>Backend — bsf-server</b></summary>

	- **Live:** [bsf-server-api.vercel.app](https://bsf-server-api.vercel.app/)
	- **Repo:** [bsf-server](https://github.com/BITSDubaiEvents/bsf-server)
	- **Tech Stack:**
		- Node.js (Express)
		- PocketBase (database)
		- Helmet, CORS, Rate Limiting
		- Netlify Functions (serverless)
		- dotenv, Nodemailer, PDFKit, QRCode
	- **Features:** Multi-category registration, validation, error handling, API endpoints, admin interface.

	</details>

	<details>
	<summary><b>Admin — bsf-admin</b></summary>

	- **Live:** [bsf-admin.bitsdubaievents.com](https://bsf-admin.bitsdubaievents.com/)
	- **Repo:** [bsf-admin](https://github.com/BITSDubaiEvents/bsf-admin)
	- **Tech Stack:**
		- Next.js (React)
		- Radix UI
		- React Hook Form
		- Tailwind CSS
		- Vercel Analytics
	- **Features:** Admin dashboard, QR scanner, event management, analytics.

	</details>

	---

	## 🚀 Quick Start

	```bash
	# Install dependencies for all projects
	cd frontend && npm install
	cd ../backend && npm install
	cd ../admin && npm install

	# Start development servers (see each repo for details)
	npm run dev
	```

	---

	## 👥 Contributors

	> View the contributor graph for each repo on GitHub:
	- [bsf-website contributors](https://github.com/BITSDubaiEvents/bsf-website/graphs/contributors)
	- [bsf-server contributors](https://github.com/BITSDubaiEvents/bsf-server/graphs/contributors)
	- [bsf-admin contributors](https://github.com/BITSDubaiEvents/bsf-admin/graphs/contributors)

	---

	## 🛠️ Contributing

	1. Fork the relevant repository
	2. Create a feature branch
	3. Submit a pull request

	For issues, use the GitHub Issues tab in the respective repo.

	---

	## 📚 Documentation

	Each project contains its own README with setup, usage, and deployment instructions. Please refer to those for details.

	---

	## 📄 License

	This workspace is licensed under the MIT License. See the LICENSE file for details.
## 📄 License

See the LICENSE file in each project for license details.
# bsf_master
