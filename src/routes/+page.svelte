<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { cubicOut } from 'svelte/easing';
	import { fade, fly, slide } from 'svelte/transition';
	let currentSlide = $state(0);
	let slideDirection = $state<'next' | 'prev'>('next');
	let zoom = $state(1);

	let activeVmLayer = $state<string | null>(null);
	let activeContainerLayer = $state<string | null>(null);

	let lifecycleStep = $state<'dockerfile' | 'build' | 'image' | 'run' | 'container'>('dockerfile');
	let lifecycleInterval = $state<any>(null);

	let activeCmd = $state<string | null>(null);
	let animState = $state<
		'idle' | 'client-to-daemon' | 'daemon-pull' | 'registry-to-daemon' | 'daemon-running'
	>('idle');
	let animLogs = $state<string[]>([]);

	let activeK8sComponent = $state<string | null>(null);

	let activeFlag = $state<string | null>(null);

	let copiedText = $state<string | null>(null);

	let activeDockerLabTab = $state('df');
	let activeTool = $state('kuma');

	const vmLayerInfo: Record<string, { title: string; desc: string; officialRef?: string }> = {
		app: {
			title: 'Application',
			desc: 'The source code, business logic, and binary executables running inside the VM.',
			officialRef:
				'Traditional deployment encapsulates the app on top of independent middleware layers.'
		},
		bins: {
			title: 'Bins/Libs',
			desc: 'System library binaries and dependency packages required by the application.',
			officialRef: 'Can conflict with other versions installed globally on the same system.'
		},
		guest: {
			title: 'Guest OS',
			desc: 'A complete guest operating system (e.g. Ubuntu, Windows Server) containing its own kernel, system files, drivers, and process managers.',
			officialRef:
				'Requires high overhead (hundreds of MBs to GBs of memory) and takes minutes to boot.'
		},
		hypervisor: {
			title: 'Hypervisor',
			desc: 'Software (like VMware, VirtualBox, KVM) that partitions, runs, and monitors virtual machines, dynamically allocating physical hardware resources.',
			officialRef:
				'Emulates physical hardware, leading to a translation penalty for CPU/memory instructions.'
		},
		host: {
			title: 'Host OS',
			desc: 'The primary physical machine operating system that runs the virtualization hypervisor.',
			officialRef: 'Provides kernel access and base system drivers to the hypervisor engine.'
		},
		hardware: {
			title: 'Infrastructure',
			desc: 'The actual bare-metal server components: CPU cores, RAM modules, network interface cards, and SSD storage arrays.',
			officialRef: 'Physical hardware layers serving as the resource foundation.'
		}
	};

	const containerLayerInfo: Record<string, { title: string; desc: string; officialRef?: string }> =
		{
			app: {
				title: 'Application',
				desc: 'The application code and custom environment configurations. Packaging is extremely lightweight.',
				officialRef:
					'OCI image format standard defines the layout of application files and directories.'
			},
			bins: {
				title: 'Bins/Libs',
				desc: 'Only the exact libraries and dependencies needed. No system tools or kernel drivers are duplicated.',
				officialRef:
					'Layered configuration allows multiple containers to share base layer assets in memory.'
			},
			engine: {
				title: 'Container Engine (Runtime)',
				desc: 'Lightweight runtime engine (e.g. Docker, containerd) that communicates directly with the Host OS kernel. Translates commands and assigns isolated namespaces.',
				officialRef:
					'Acts as the intermediary agent between the containers and the operating system.'
			},
			host: {
				title: 'Host OS (Shared Kernel)',
				desc: 'The underlying operating system. All containers run directly as isolated processes sharing the Host OS kernel.',
				officialRef:
					'Eliminates the Guest OS layer entirely. Delivers near bare-metal performance and instant boot times.'
			},
			hardware: {
				title: 'Infrastructure',
				desc: 'Physical or cloud servers (like AWS EC2 or bare-metal machines) that run the Host OS kernel.',
				officialRef:
					'Resources are dynamically allocated to containers only on-demand, avoiding idle allocation wastes.'
			}
		};

	const k8sComponentInfo: Record<
		string,
		{ title: string; type: string; desc: string; officialRef: string }
	> = {
		apiserver: {
			title: 'kube-apiserver',
			type: 'Control Plane Component',
			desc: 'The primary frontend interface for the Kubernetes control plane. Exposes the Kubernetes API, processing configuration schema requests (YAML/JSON) from users, CLI tools, and nodes.',
			officialRef:
				'The API server scales horizontally. It validates and configures data for objects including pods, services, replicationcontrollers, and others.'
		},
		etcd: {
			title: 'etcd',
			type: 'Control Plane Component',
			desc: "Consistent, highly-available distributed key-value store used as Kubernetes' backing database for all cluster state records, secrets, and configurations.",
			officialRef:
				'Always have a backup plan for etcd data. All Kubernetes objects are stored in etcd.'
		},
		scheduler: {
			title: 'kube-scheduler',
			type: 'Control Plane Component',
			desc: 'Watches for newly created Pods with no assigned worker node, and selects the optimal node for them to run on based on resource requirements, policy constraints, and affinity rules.',
			officialRef:
				'Factors taken into account for scheduling decisions include: individual and collective resource requirements, hardware/software/policy constraints, affinity and anti-affinity specifications.'
		},
		controller: {
			title: 'kube-controller-manager',
			type: 'Control Plane Component',
			desc: 'Runs daemon control loops that monitor the shared state of the cluster through the apiserver and make changes attempting to move the current state towards the desired state.',
			officialRef:
				'Logically, each controller is a separate process, but to reduce complexity, they are all compiled into a single binary and run in a single process.'
		},
		kubelet: {
			title: 'kubelet',
			type: 'Node Component',
			desc: 'An agent running on every worker node in the cluster. It receives PodSpecs (typically from the apiserver) and ensures that the containers described in those specs are running and healthy.',
			officialRef:
				'The kubelet takes a set of PodSpecs that are provided through various mechanisms and ensures that the containers described in those PodSpecs are running and healthy.'
		},
		proxy: {
			title: 'kube-proxy',
			type: 'Node Component',
			desc: 'A network proxy running on each node. It maintains network rules on the host nodes to allow network communication to Pods from network sessions inside or outside of the cluster.',
			officialRef:
				'kube-proxy uses OS packet filtering layers (like iptables or IPVS) if available, falling back to forwarding traffic itself.'
		},
		runtime: {
			title: 'Container Runtime',
			type: 'Node Component',
			desc: 'The software engine executing the actual containers. Kubernetes supports Container Runtime Interface (CRI) runtimes such as containerd, CRI-O, and other OCI-compliant implementations.',
			officialRef:
				'You need to install a container runtime into each node in the cluster so that Pods can run there.'
		},
		pod: {
			title: 'Pod (Instance)',
			type: 'Workload Object',
			desc: 'The smallest deployable unit in Kubernetes. A Pod hosts one or more containers, sharing storage and network resources, and running with a shared context on the same node.',
			officialRef: 'A Pod represents a single instance of a running process in your cluster.'
		}
	};

	const slidesCount = 39;

	function handleKeyDown(event: KeyboardEvent) {
		const key = event.key;
		if (key === 'ArrowRight' || key === ' ' || key === 'PageDown' || key === 'Enter') {
			nextSlide();
		} else if (key === 'ArrowLeft' || key === 'PageUp') {
			prevSlide();
		} else if (key === 'ArrowUp') {
			zoomIn();
		} else if (key === 'ArrowDown') {
			zoomOut();
		} else if (key === 'Escape' || key === 'Home') {
			currentSlide = 0;
		} else if (key === 'End') {
			currentSlide = slidesCount - 1;
		}
	}

	function nextSlide() {
		if (currentSlide < slidesCount - 1) {
			slideDirection = 'next';
			currentSlide++;
			resetInteractiveStates();
		}
	}

	function prevSlide() {
		if (currentSlide > 0) {
			slideDirection = 'prev';
			currentSlide--;
			resetInteractiveStates();
		}
	}

	function zoomIn() {
		if (zoom < 2.5) zoom = Math.round((zoom + 0.1) * 10) / 10;
	}

	function zoomOut() {
		if (zoom > 0.8) zoom = Math.round((zoom - 0.1) * 10) / 10;
	}

	function resetInteractiveStates() {
		activeVmLayer = null;
		activeContainerLayer = null;
		activeCmd = null;
		animState = 'idle';
		animLogs = [];
		activeK8sComponent = null;
		activeFlag = null;
	}

	function copyCode(text: string) {
		navigator.clipboard.writeText(text).then(() => {
			copiedText = 'Copied to clipboard!';
			setTimeout(() => {
				copiedText = null;
			}, 2000);
		});
	}

	function startLifecycleLoop() {
		if (lifecycleInterval) clearInterval(lifecycleInterval);
		lifecycleInterval = setInterval(() => {
			if (lifecycleStep === 'dockerfile') {
				lifecycleStep = 'build';
			} else if (lifecycleStep === 'build') {
				lifecycleStep = 'image';
			} else if (lifecycleStep === 'image') {
				lifecycleStep = 'run';
			} else if (lifecycleStep === 'run') {
				lifecycleStep = 'container';
			} else {
				lifecycleStep = 'dockerfile';
			}
		}, 3000);
	}

	function runClientCommand(cmd: 'build' | 'pull' | 'run') {
		activeCmd = cmd;
		animLogs = [];
		animState = 'client-to-daemon';

		if (cmd === 'build') {
			animLogs = ['1. Client sends Dockerfile context to Daemon (dockerd)...'];
			setTimeout(() => {
				animState = 'daemon-running';
				animLogs = [
					...animLogs,
					'2. Daemon parses Dockerfile instructions.',
					'3. Daemon generates OCI read-only layers in Local Cache.',
					"4. Success: Built image 'flask-app:v1' locally."
				];
			}, 1500);
		} else if (cmd === 'pull') {
			animLogs = ["1. Client requests daemon to pull image 'postgres:15-alpine'..."];
			setTimeout(() => {
				animState = 'daemon-pull';
				animLogs = [...animLogs, '2. Daemon queries Registry (Docker Hub)...'];
				setTimeout(() => {
					animState = 'registry-to-daemon';
					animLogs = [
						...animLogs,
						'3. Registry streams image layers to Daemon...',
						'4. Success: Image pulled and registered in Local Cache.'
					];
				}, 1500);
			}, 1000);
		} else if (cmd === 'run') {
			animLogs = ["1. Client calls REST API: POST /containers/create 'flask-app:v1'..."];
			setTimeout(() => {
				animState = 'daemon-running';
				animLogs = [
					...animLogs,
					"2. Daemon loads cached 'flask-app:v1' image.",
					'3. Daemon allocates isolated Network & Volume bridges.',
					'4. Daemon spins up container process, adding Read-Write layer.'
				];
				setTimeout(() => {
					animState = 'daemon-running';
					animLogs = [...animLogs, '5. Success: Container started. Port 5000 mapped to host.'];
				}, 1000);
			}, 1200);
		}
	}

	onMount(() => {
		if (typeof localStorage !== 'undefined') {
			const saved = localStorage.getItem('currentSlide');
			if (saved !== null) {
				const parsed = parseInt(saved, 10);
				if (!isNaN(parsed) && parsed >= 0 && parsed < slidesCount) {
					currentSlide = parsed;
				}
			}
		}
		startLifecycleLoop();
	});

	onDestroy(() => {
		if (lifecycleInterval) clearInterval(lifecycleInterval);
	});

	$effect(() => {
		if (typeof document !== 'undefined') {
			document.documentElement.style.fontSize = `${zoom * 100}%`;
		}
	});

	$effect(() => {
		if (typeof localStorage !== 'undefined') {
			localStorage.setItem('currentSlide', currentSlide.toString());
		}
	});
</script>

<svelte:window onkeydown={handleKeyDown} />

<svelte:head>
	<title>Containerization & Orchestration Deep Dive</title>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700;800&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<main
	class="relative flex h-dvh w-screen overflow-hidden bg-black font-sans text-slate-900 select-none"
>
	<div class="relative flex h-full w-full flex-col overflow-hidden bg-white">
		{#key currentSlide}
			<div
				class="absolute inset-0 flex flex-col overflow-y-auto p-4 text-lg"
				in:fly={{
					x: slideDirection === 'next' ? 80 : -80,
					duration: 500,
					easing: cubicOut,
					opacity: 0
				}}
				out:fly={{
					x: slideDirection === 'next' ? -80 : 80,
					duration: 350,
					easing: cubicOut,
					opacity: 0
				}}
			>
				<!-- Summit-Grade Content Wrapper: Natively centers on ultra-wides while covering full-screen view -->
				<div class="mx-auto flex h-full w-full max-w-7xl flex-col justify-between">
					{#if currentSlide === 0}
						<div class="mx-auto flex h-full w-full max-w-7xl flex-col justify-between py-12">
							<div class="flex w-full justify-start">
								<div
									class="rounded-full border border-blue-200/60 bg-blue-50/80 px-4 py-1.5 text-xs font-bold tracking-wider text-blue-700 uppercase shadow-xs backdrop-blur-sm"
								>
									Developer Guide & Hands-on Deep Dive
								</div>
							</div>

							<div
								class="my-auto grid w-full grid-cols-1 items-center gap-12 md:grid-cols-2 md:gap-24"
							>
								<div class="flex flex-col items-start space-y-6">
									<h1
										class="text-4xl leading-[0.95] font-extrabold tracking-tighter text-slate-950 sm:text-5xl md:text-6xl"
									>
										Containerization<br />& Orchestration
									</h1>
									<p
										class="max-w-xl text-xl leading-relaxed font-normal text-slate-600 sm:text-2xl"
									>
										Master the core ecosystem: Virtualization vs. Containers, Docker Architecture,
										CLI deep-dives, Compose Multi-Service Stacks, and Kubernetes Orchestration.
									</p>
								</div>

								<!-- Right Column: Featured Technologies (Big Logos) -->
								<div class="flex w-full flex-col gap-6 md:pl-12">
									<h3 class="text-xs font-bold tracking-widest text-slate-400 uppercase">
										Featured Technologies
									</h3>

									<div
										class="group relative flex w-full items-center gap-6 rounded-3xl border border-slate-100 bg-slate-50 p-6 shadow-inner transition-all duration-300 hover:border-blue-100 hover:bg-white hover:shadow-lg"
									>
										<div
											class="flex h-24 w-24 shrink-0 items-center justify-center rounded-2xl bg-white p-4 shadow-sm ring-1 ring-black/5 transition-all duration-300 group-hover:scale-105"
										>
											<img
												src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg"
												alt="Docker Logo"
												class="h-16 w-16"
											/>
										</div>
										<div class="flex flex-col">
											<span class="text-3xl font-bold text-slate-950">Docker</span>
											<span class="mt-1 text-slate-600">Engine & Compose</span>
										</div>
										<div
											class="absolute top-6 right-6 opacity-0 transition-opacity group-hover:opacity-100"
										>
											<svg
												class="h-6 w-6 text-blue-500"
												fill="none"
												viewBox="0 0 24 24"
												stroke="currentColor"
												><path
													stroke-linecap="round"
													stroke-linejoin="round"
													stroke-width="2"
													d="M13 7l5 5m0 0l-5 5m5-5H6"
												/></svg
											>
										</div>
									</div>

									<!-- Kubernetes Card -->
									<div
										class="group relative flex w-full items-center gap-6 rounded-3xl border border-slate-100 bg-slate-50 p-6 shadow-inner transition-all duration-300 hover:border-blue-100 hover:bg-white hover:shadow-lg"
									>
										<div
											class="flex h-24 w-24 shrink-0 items-center justify-center rounded-2xl bg-white p-4 shadow-sm ring-1 ring-black/5 transition-all duration-300 group-hover:scale-105"
										>
											<img
												src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-plain.svg"
												alt="Kubernetes Logo"
												class="h-16 w-16"
											/>
										</div>
										<div class="flex flex-col">
											<span class="text-3xl font-bold text-slate-950">Kubernetes</span>
											<span class="mt-1 text-slate-600">Orchestration & Scaling</span>
										</div>
										<div
											class="absolute top-6 right-6 opacity-0 transition-opacity group-hover:opacity-100"
										>
											<svg
												class="h-6 w-6 text-blue-500"
												fill="none"
												viewBox="0 0 24 24"
												stroke="currentColor"
												><path
													stroke-linecap="round"
													stroke-linejoin="round"
													stroke-width="2"
													d="M13 7l5 5m0 0l-5 5m5-5H6"
												/></svg
											>
										</div>
									</div>
								</div>
							</div>

							<!-- Footer: Context, Social ID & Clear Navigation Instruction -->
							<div
								class="flex w-full items-center justify-between border-t border-slate-100 pt-6 text-sm font-medium text-slate-400"
							>
								<div class="flex items-center gap-3">
									<a
										href="https://thankyoucode.vercel.app/"
										target="_blank"
										rel="noopener noreferrer"
										class="text-blue-600"
									>
										@thankyoucode &bull; <strong class="text-slate-700">Kishan Jat</strong> &bull;
										<i class="font-normal text-slate-500">Built with curiosity</i>
									</a>
								</div>
								<div
									class="rounded border border-slate-200 bg-slate-100 px-3 py-1 font-mono text-xs text-slate-500 shadow-xs"
								>
									Navigation: Use Left/Right Arrow Keys or Space to Navigate
								</div>
							</div>
						</div>
						<!-- SLIDE 1: WHAT IS CONTAINERIZATION -->
					{:else if currentSlide === 1}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Introduction</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									What is Containerization?
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#FF9900] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Containerization is a software deployment process that bundles an application’s
									code with all the files and libraries it needs to run on any infrastructure."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— AWS Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-2 gap-8 pt-4">
									<div class="space-y-2">
										<h3 class="font-semibold text-slate-800">Traditional Deployment</h3>
										<p class="">
											Required OS-specific builds matching target machines. Application components
											were coupled directly with local OS system-wide runtime libraries, risking
											version mismatch conflicts and execution failures.
										</p>
									</div>
									<div class="space-y-2">
										<h3 class="font-semibold text-slate-800">Containerized Deployment</h3>
										<p class="">
											Packages application binaries and system configurations into a single,
											immutable unit (container image). Runs consistently across any host operating
											system that supports a container engine.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">Source: Amazon Web Services (AWS) Developer Portal</div>
						</div>

						<!-- SLIDE 2: VIRTUALIZATION VS CONTAINERIZATION (CONCEPTS) -->
					{:else if currentSlide === 2}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Introduction</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Virtualization vs. Containerization
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-4">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<div class="flex items-center gap-2">
											<div class="h-3 w-3 rounded-full bg-red-400"></div>
											<h3 class="text-lg font-bold text-slate-800">Virtual Machines (VMs)</h3>
										</div>
										<p class="">
											<strong>Hardware-Level Virtualization</strong>: Emulates physical hardware
											using a Hypervisor. Each VM packages its own complete guest operating system,
											including kernel, device drivers, and system directories.
										</p>
										<ul class="list-inside list-disc space-y-2 pt-2">
											<li>High memory and storage footprint (gigabytes)</li>
											<li>Slower start times (minutes to boot guest OS)</li>
											<li>Translation layer performance penalty</li>
										</ul>
									</div>

									<div class="space-y-3 rounded-2xl border border-blue-100/50 bg-blue-50/50 p-6">
										<div class="flex items-center gap-2">
											<div class="h-3 w-3 rounded-full bg-[#2496ED]"></div>
											<h3 class="text-lg font-bold text-slate-800">Containers</h3>
										</div>
										<p class="">
											<strong>Operating System Virtualization</strong>: Virtualizes the OS
											user-space. Containers share the single host kernel and run as isolated
											processes directly on the host machine.
										</p>
										<ul class="list-inside list-disc space-y-2 pt-2">
											<li>Minimal resource usage (megabytes)</li>
											<li>Instant start-up (milliseconds)</li>
											<li>Near bare-metal performance, no Hypervisor overhead</li>
										</ul>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Comparison of abstraction levels: Hardware vs. OS kernel
							</div>
						</div>

						<!-- SLIDE 3: INTERACTIVE VM VS CONTAINER ARCHITECTURE VISUAL -->
					{:else if currentSlide === 3}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Interactive Architecture Diagram</span
								>
							</div>

							<div class="my-auto grid w-full grid-cols-10 items-center gap-8">
								<div class="col-span-3 space-y-1.5">
									<h3 class="mb-2 text-center text-base font-bold tracking-wider uppercase">
										Virtual Machine
									</h3>

									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-green-200 px-4 py-2.5 text-center font-bold transition-all {activeVmLayer ===
										'app'
											? 'scale-[1.03] bg-green-500 text-white'
											: 'bg-green-50 text-green-700'}"
										onmouseover={() => (activeVmLayer = 'app')}
										onmouseleave={() => (activeVmLayer = null)}
									>
										App A / App B
									</div>

									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-emerald-200 px-4 py-2.5 text-center font-bold transition-all {activeVmLayer ===
										'bins'
											? 'scale-[1.03] bg-emerald-500 text-white'
											: 'bg-emerald-50 text-emerald-700'}"
										onmouseover={() => (activeVmLayer = 'bins')}
										onmouseleave={() => (activeVmLayer = null)}
									>
										Bins / Libs
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-red-200 px-4 py-3 text-center font-bold transition-all {activeVmLayer ===
										'guest'
											? 'scale-[1.03] bg-red-500 text-white'
											: 'bg-red-50 text-red-700'}"
										onmouseover={() => (activeVmLayer = 'guest')}
										onmouseleave={() => (activeVmLayer = null)}
									>
										Guest OS (Full Kernel)
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-amber-200 px-4 py-3 text-center font-bold transition-all {activeVmLayer ===
										'hypervisor'
											? 'scale-[1.03] bg-amber-500 text-white'
											: 'bg-amber-50 text-amber-700'}"
										onmouseover={() => (activeVmLayer = 'hypervisor')}
										onmouseleave={() => (activeVmLayer = null)}
									>
										Hypervisor
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-slate-200 px-4 py-2.5 text-center font-bold transition-all {activeVmLayer ===
										'host'
											? 'scale-[1.03] bg-slate-700 text-white'
											: 'bg-slate-100 text-slate-600'}"
										onmouseover={() => (activeVmLayer = 'host')}
										onmouseleave={() => (activeVmLayer = null)}
									>
										Host OS
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-slate-300 px-4 py-2.5 text-center font-bold transition-all {activeVmLayer ===
										'hardware'
											? 'scale-[1.03] bg-slate-900 text-white'
											: 'bg-slate-200 text-slate-800'}"
										onmouseover={() => (activeVmLayer = 'hardware')}
										onmouseleave={() => (activeVmLayer = null)}
									>
										Physical Infrastructure
									</div>
								</div>

								<!-- Container Stack -->
								<div class="col-span-3 space-y-1.5">
									<h3 class="mb-2 text-center text-base font-bold tracking-wider uppercase">
										Containerization
									</h3>
									<!-- Container Stack Layers -->
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-green-200 px-4 py-2.5 text-center font-bold transition-all {activeContainerLayer ===
										'app'
											? 'scale-[1.03] bg-green-500 text-white'
											: 'bg-green-50 text-green-700'}"
										onmouseover={() => (activeContainerLayer = 'app')}
										onmouseleave={() => (activeContainerLayer = null)}
									>
										App A / App B
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-emerald-200 px-4 py-2.5 text-center font-bold transition-all {activeContainerLayer ===
										'bins'
											? 'scale-[1.03] bg-emerald-500 text-white'
											: 'bg-emerald-50 text-emerald-700'}"
										onmouseover={() => (activeContainerLayer = 'bins')}
										onmouseleave={() => (activeContainerLayer = null)}
									>
										Bins / Libs
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-blue-200 px-4 py-6 text-center font-bold transition-all {activeContainerLayer ===
										'engine'
											? 'scale-[1.03] bg-[#2496ED] text-white'
											: 'bg-blue-50 text-[#2496ED]'}"
										onmouseover={() => (activeContainerLayer = 'engine')}
										onmouseleave={() => (activeContainerLayer = null)}
									>
										Container Engine (Runtime)
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-slate-200 px-4 py-3 text-center font-bold transition-all {activeContainerLayer ===
										'host'
											? 'scale-[1.03] bg-slate-700 text-white'
											: 'bg-slate-100 text-slate-600'}"
										onmouseover={() => (activeContainerLayer = 'host')}
										onmouseleave={() => (activeContainerLayer = null)}
									>
										Host OS (Shared Kernel)
									</div>
									<!-- svelte-ignore a11y_mouse_events_have_key_events -->
									<div
										role="button"
										tabindex="0"
										class="cursor-pointer rounded-lg border border-slate-300 px-4 py-2.5 text-center font-bold transition-all {activeContainerLayer ===
										'hardware'
											? 'scale-[1.03] bg-slate-900 text-white'
											: 'bg-slate-200 text-slate-800'}"
										onmouseover={() => (activeContainerLayer = 'hardware')}
										onmouseleave={() => (activeContainerLayer = null)}
									>
										Physical Infrastructure
									</div>
								</div>

								<!-- Description Card -->
								<div
									class="col-span-4 flex h-full min-h-64 flex-col justify-center rounded-2xl border border-slate-100 bg-slate-50 p-6"
								>
									{#if activeVmLayer}
										<div in:fade={{ duration: 100 }}>
											<span class="font-bold tracking-wider text-red-500 uppercase"
												>Virtual Machine</span
											>
											<h4 class="mt-1.5 text-lg font-bold text-slate-800">
												{vmLayerInfo[activeVmLayer].title}
											</h4>
											<p class="mt-2.5">
												{vmLayerInfo[activeVmLayer].desc}
											</p>
											<p
												class="mt-3.5 border-t border-slate-200/60 pt-2.5 text-sm text-slate-400 italic"
											>
												{vmLayerInfo[activeVmLayer].officialRef}
											</p>
										</div>
									{:else if activeContainerLayer}
										<div in:fade={{ duration: 100 }}>
											<span class="font-bold tracking-wider text-blue-500 uppercase"
												>Container Layer</span
											>
											<h4 class="mt-1.5 text-lg font-bold text-slate-800">
												{containerLayerInfo[activeContainerLayer].title}
											</h4>
											<p class="mt-2.5">
												{containerLayerInfo[activeContainerLayer].desc}
											</p>
											<p
												class="mt-3.5 border-t border-slate-200/60 pt-2.5 text-sm text-slate-400 italic"
											>
												{containerLayerInfo[activeContainerLayer].officialRef}
											</p>
										</div>
									{:else}
										<div class="text-center italic">
											Hover over any layer of the architecture stacks to inspect its role and
											details.
										</div>
									{/if}
								</div>
							</div>

							<div class="mt-2 text-sm">
								Notice the complete removal of the Guest OS kernel from the Container Stack.
							</div>
						</div>

						<!-- SLIDE 4: THE FOUR LAYERS OF CONTAINERIZATION -->
					{:else if currentSlide === 4}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Introduction</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									The Four Layers of Containerization
								</h2>

								<div class="grid grid-cols-4 gap-6 pt-4">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-white p-5 shadow-sm">
										<div class="text-2xl font-extrabold text-slate-300">01</div>
										<h3 class="font-bold text-slate-800">Infrastructure</h3>
										<p class="">
											The physical computer system, bare-metal server, or cloud computing virtual
											instance (e.g. AWS EC2) representing the underlying CPU, Memory, and Disk.
										</p>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-white p-5 shadow-sm">
										<div class="text-2xl font-extrabold text-slate-300">02</div>
										<h3 class="font-bold text-slate-800">Operating System</h3>
										<p class="">
											The Host OS providing the core operational kernel. In modern cloud setups,
											Linux distributions are standard, but Windows Server is also supported.
										</p>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-white p-5 shadow-sm">
										<div class="text-2xl font-extrabold text-slate-300">03</div>
										<h3 class="font-bold text-[#2496ED]">Container Engine</h3>
										<p class="">
											The container engine or container runtime (e.g. Docker, containerd) that acts
											as the intermediary, requesting Host resources and isolating running apps.
										</p>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-white p-5 shadow-sm">
										<div class="text-2xl font-extrabold text-slate-300">04</div>
										<h3 class="font-bold text-slate-800">App & Dependencies</h3>
										<p class="">
											The topmost layer containing the application code, custom binaries, and
											dependent package assets, packaged cleanly as a read-only OCI image.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Source: Open Container Initiative (OCI) Layer Standards
							</div>
						</div>

						<!-- SLIDE 5: LINUX KERNEL MECHANISMS -->
					{:else if currentSlide === 5}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Deep Dive Technology</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									How Containerization Works in the Kernel
								</h2>
								<p class="max-w-2xl">
									Docker and other container runtime engines do not emulate hardware. They rely
									directly on key virtualization helper hooks built into the Linux kernel:
								</p>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-900">1. Namespaces (Isolation)</h3>
										<p class="">
											Isolates resources so processes cannot see other processes on the host. Key
											namespaces:
										</p>
										<ul class="list-inside list-disc space-y-1">
											<li><code>pid</code> (Process IDs)</li>
											<li><code>net</code> (Network interfaces)</li>
											<li><code>mnt</code> (Mount filesystem)</li>
											<li><code>ipc</code> (Inter-process comms)</li>
										</ul>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-900">2. Control Groups / cgroups</h3>
										<p class="">
											Allows resource limiting and metering. Ensures a single container does not
											exhaust host memory or CPU resources, preventing denial-of-service vectors.
										</p>
										<ul class="list-inside list-disc space-y-1">
											<li>Limits CPU allocation limits</li>
											<li>Locks max allowable Memory footprint</li>
											<li>Throttles raw Disk I/O limits</li>
										</ul>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-900">3. OverlayFS (Layering)</h3>
										<p class="">
											A union filesystem that overlays multiple directories. Combines read-only base
											system layers with a thin read-write container runtime layer.
										</p>
										<ul class="list-inside list-disc space-y-1">
											<li>Instantly clone filesystems</li>
											<li>Shared file caching in RAM</li>
											<li>Copy-On-Write (CoW) optimizations</li>
										</ul>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								These low-overhead kernel primitives remove the need for Hypervisors.
							</div>
						</div>

						<!-- SLIDE 6: BENEFITS OF CONTAINERIZATION -->
					{:else if currentSlide === 6}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Introduction</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Key Benefits of Containerization
								</h2>

								<div class="grid grid-cols-2 gap-6 pt-4">
									<div class="flex gap-4">
										<div
											class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-blue-50 font-bold text-blue-600"
										>
											1
										</div>
										<div class="space-y-1">
											<h3 class="font-bold text-slate-800">Portability</h3>
											<p class="">
												Build an application once and deploy it across public clouds, local
												development environments, and multiple host systems without rewriting any
												code.
											</p>
										</div>
									</div>

									<div class="flex gap-4">
										<div
											class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-emerald-50 font-bold text-emerald-600"
										>
											2
										</div>
										<div class="space-y-1">
											<h3 class="font-bold text-slate-800">Scalability</h3>
											<p class="">
												Containers do not duplicate an operating system kernel. They launch
												instantly (milliseconds), allowing autoscalers to handle real-time traffic
												spikes with ease.
											</p>
										</div>
									</div>

									<div class="flex gap-4">
										<div
											class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-purple-50 font-bold text-purple-600"
										>
											3
										</div>
										<div class="space-y-1">
											<h3 class="font-bold text-slate-800">Fault Tolerance</h3>
											<p class="">
												Containers run in isolated kernel user spaces. If a single microservice
												crashes or experiences memory leaks, adjacent containers are unaffected,
												maintaining host uptime.
											</p>
										</div>
									</div>

									<div class="flex gap-4">
										<div
											class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-amber-50 font-bold text-amber-600"
										>
											4
										</div>
										<div class="space-y-1">
											<h3 class="font-bold text-slate-800">Agility</h3>
											<p class="">
												Enables rapid changes to app features without breaking local host system
												packages. Reduces delivery friction in continuous delivery (CI/CD)
												pipelines.
											</p>
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								AWS Official documentation highlights these four critical business drivers.
							</div>
						</div>

						<!-- SLIDE 7: CONTAINERIZATION USE CASES -->
					{:else if currentSlide === 7}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Introduction</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Containerization Use Cases
								</h2>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<div
											class="flex h-8 w-8 items-center justify-center rounded-full bg-blue-100 text-blue-700"
										>
											<!-- Cloud SVG -->
											<svg viewBox="0 0 24 24" class="h-4 w-4 fill-current"
												><path
													d="M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"
												/></svg
											>
										</div>
										<h3 class="font-bold text-slate-900">Cloud Migration</h3>
										<p class="">
											The "Lift-and-Shift" approach. Encapsulate legacy applications in
											OCI-compliant containers, deploying them to cloud servers directly without
											rewriting the monolithic base code.
										</p>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<div
											class="flex h-8 w-8 items-center justify-center rounded-full bg-emerald-100 text-emerald-700"
										>
											<!-- Microservice node SVG -->
											<svg viewBox="0 0 24 24" class="h-4 w-4 fill-current"
												><path
													d="M4 8h4V4H4v4zm6 12h4v-4h-4v4zm0-12h4V4h-4v4zm0 6h4v-4h-4v4zM4 14h4v-4H4v4zm12 6h4v-4h-4v4zm0-12h4V4h-4v4zm0 6h4v-4h-4v4zM4 20h4v-4H4v4z"
												/></svg
											>
										</div>
										<h3 class="font-bold text-slate-900">Microservices Architecture</h3>
										<p class="">
											Deconstruct application features (billing, user database, frontends) into
											independent services. Containers serve as isolation chambers, allowing
											developers to scale microservices independently.
										</p>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<div
											class="flex h-8 w-8 items-center justify-center rounded-full bg-purple-100 text-purple-700"
										>
											<!-- Devices SVG -->
											<svg viewBox="0 0 24 24" class="h-4 w-4 fill-current"
												><path
													d="M4 6h18V4H4c-1.1 0-2 .9-2 2v11H0v3h14v-3H4V6zm19 2h-6c-.55 0-1 .45-1 1v10c0 .55.45 1 1 1h6c.55 0 1-.45 1-1V9c0-.55-.45-1-1-1zm-1 9h-4v-7h4v7z"
												/></svg
											>
										</div>
										<h3 class="font-bold text-slate-900">IoT & Edge Devices</h3>
										<p class="">
											Devices with minimal memory resources (routers, smart meters, sensors).
											Container engines let developers push code updates securely without complex
											firmware flashing.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Containers standardize software delivery across all hardware classes.
							</div>
						</div>

						<!-- SLIDE 8: WHAT IS DOCKER -->
					{:else if currentSlide === 8}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker Platform</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">What is Docker?</h2>

								<p class="max-w-3xl text-lg font-light text-slate-700"></p>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#FF9900] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Docker is an open-source platform that simplifies creating, deploying, running,
									and managing applications inside isolated, lightweight container runtime
									environments."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Docker Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-2 gap-8 pt-4">
									<div class="space-y-2">
										<h3 class="font-bold text-slate-800">Docker Engine Architecture</h3>
										<p class="">
											A client-server application consisting of a persistent background daemon
											process (<code>dockerd</code>), an API specification layer, and a command-line
											interface CLI (<code>docker</code>) client.
										</p>
									</div>
									<div class="space-y-2">
										<h3 class="font-bold text-slate-800">Workload Lifecycle</h3>
										<p class="">
											Developers specify instructions inside a <code>Dockerfile</code>. Docker
											builds this into a read-only <code>Image</code>, which is then deployed as a
											runnable, isolated <code>Container</code>.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Source: Docker Official Documentation (docs.docker.com)
							</div>
						</div>

						<!-- SLIDE 9: INTERACTIVE DOCKER CLIENT-SERVER ARCHITECTURE -->
					{:else if currentSlide === 9}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-xs font-bold tracking-wider text-slate-400 uppercase"
									>Interactive Architecture Flow</span
								>
							</div>

							<div class="my-auto grid grid-cols-3 items-stretch gap-6">
								<!-- Client -->
								<div
									class="flex flex-col justify-between space-y-4 rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									<div>
										<h3 class="text-sm font-bold tracking-wider text-slate-800 uppercase">
											Client (CLI)
										</h3>
										<p class="mt-1 text-slate-500">Triggers REST API commands.</p>
									</div>

									<div class="flex flex-col gap-2">
										<button
											class="flex items-center justify-between rounded-lg border px-3 py-2 text-left font-mono text-xs transition-all {activeCmd ===
											'build'
												? 'border-[#2496ED] bg-[#2496ED] text-white'
												: 'bg-white text-slate-700'}"
											onclick={() => runClientCommand('build')}
										>
											<span>docker build</span>
											<span class=" opacity-75">→</span>
										</button>
										<button
											class="flex items-center justify-between rounded-lg border px-3 py-2 text-left font-mono text-xs transition-all {activeCmd ===
											'pull'
												? 'border-[#2496ED] bg-[#2496ED] text-white'
												: 'bg-white text-slate-700'}"
											onclick={() => runClientCommand('pull')}
										>
											<span>docker pull</span>
											<span class=" opacity-75">→</span>
										</button>
										<button
											class="flex items-center justify-between rounded-lg border px-3 py-2 text-left font-mono text-xs transition-all {activeCmd ===
											'run'
												? 'border-[#2496ED] bg-[#2496ED] text-white'
												: 'bg-white text-slate-700'}"
											onclick={() => runClientCommand('run')}
										>
											<span>docker run</span>
											<span class=" opacity-75">→</span>
										</button>
									</div>
								</div>

								<!-- Host (Daemon) -->
								<div
									class="relative flex flex-col justify-between space-y-4 rounded-2xl border border-blue-100/50 bg-blue-50/20 p-5"
								>
									{#if animState === 'client-to-daemon'}
										<div
											class="absolute top-1/2 left-0 h-2.5 w-2.5 animate-ping rounded-full bg-blue-500"
										></div>
									{/if}
									<div>
										<h3 class="text-sm font-bold tracking-wider text-slate-800 uppercase">
											Docker Host (Daemon)
										</h3>
										<p class="mt-1 text-slate-500">dockerd listens and manages objects.</p>
									</div>

									<div class="space-y-2 text-xs">
										<div
											class="flex items-center justify-between rounded-lg border border-slate-100 bg-white p-2"
										>
											<span class="font-bold text-slate-700">Images Cache</span>
											<span class="rounded bg-slate-100 px-1.5 py-0.5 font-mono text-slate-500">
												{activeCmd === 'build' || activeCmd === 'pull' ? 'Updated' : 'Read-Only'}
											</span>
										</div>
										<div
											class="flex items-center justify-between rounded-lg border border-slate-100 bg-white p-2"
										>
											<span class="font-bold text-slate-700">Containers</span>
											<span class="rounded bg-green-100 px-1.5 py-0.5 font-mono text-green-700">
												{activeCmd === 'run' && animState === 'daemon-running'
													? 'Active'
													: 'Isolated'}
											</span>
										</div>
									</div>
								</div>

								<!-- Registry -->
								<div
									class="flex flex-col justify-between space-y-4 rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									<div>
										<h3 class="text-sm font-bold tracking-wider text-slate-800 uppercase">
											Registry (Hub)
										</h3>
										<p class="mt-1 text-slate-500">Image library storage.</p>
									</div>

									<div
										class="border-slate-150 flex flex-col items-center justify-center gap-1 rounded-xl border bg-white p-4"
									>
										<div class="text-xs font-bold text-slate-700">Docker Hub</div>
										<div class="font-mono text-slate-400">registry.hub.docker.com</div>
										{#if animState === 'daemon-pull' || animState === 'registry-to-daemon'}
											<div class="mt-2 h-1.5 w-1.5 animate-bounce rounded-full bg-[#FF9900]"></div>
										{/if}
									</div>
								</div>
							</div>

							<!-- Logs area -->
							<div
								class="h-20 overflow-y-auto rounded-xl bg-slate-900 p-3 font-mono text-xs text-emerald-400"
							>
								{#if animLogs.length === 0}
									<span class="text-slate-500"
										>// Click a command button on the Client CLI to trace the architectural request
										cycle...</span
									>
								{:else}
									{#each animLogs as log}
										<div transition:slide={{ duration: 150 }}>{log}</div>
									{/each}
								{/if}
							</div>
						</div>
					{:else if currentSlide === 10}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker Platform</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Core Docker Objects
								</h2>

								<div class="grid grid-cols-3 gap-6 pt-2">
									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="text-base font-bold text-slate-800">Images</h3>
										<p class="">
											Read-only filesystem templates constructed of multiple stacked layer caches.
											Defines base OS and files.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="text-base font-bold text-slate-800">Containers</h3>
										<p class="">
											Active, runnable instances of a Docker Image. Adds a thin, writable overlay
											layer on startup.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="text-base font-bold text-slate-800">Registries</h3>
										<p class="">
											Storage hubs for tracking images. Supports pull/push distributions (e.g.
											Docker Hub, AWS ECR).
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="text-base font-bold text-slate-800">Volumes</h3>
										<p class="">
											Persistent directory mounts mapped from host filesystem directly to runtimes,
											bypasses container layer.
										</p>
									</div>

									<div
										class="col-span-1 space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-5 lg:col-span-2"
									>
										<h3 class="text-base font-bold text-slate-800">Networks</h3>
										<p class="">
											Virtual networking overlays that bind and isolate container interface
											communications automatically.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Objects are created and manipulated via the Docker REST API interface.
							</div>
						</div>

						<!-- SLIDE 11: PRACTICAL INSTALLING DOCKER -->
					{:else if currentSlide === 11}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Practical Lab</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Installing & Configuring Docker
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-2">
									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">1. Developer Desktop Install</h3>
											<p class="">
												Install <strong>Docker Desktop</strong> (macOS, Windows, Linux UI). It
												automatically packages a local virtualization layer, <code>dockerd</code> engine,
												compose CLI, and a single-node Kubernetes minicluster.
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">
												2. Production Server Install (Linux Script)
											</h3>
											<p class="">
												Automated convenience script install for headless Linux environments:
											</p>
											<div
												class="relative mt-2 rounded-lg bg-slate-900 p-3 font-mono text-slate-100"
											>
												<button
													class="absolute top-2 right-2 text-sm text-slate-400 hover:text-white"
													onclick={() =>
														copyCode(
															'curl -fsSL https://get.docker.com -o get-docker.sh\nsudo sh get-docker.sh'
														)}>Copy</button
												>
												curl -fsSL https://get.docker.com -o get-docker.sh<br />
												sudo sh get-docker.sh
											</div>
										</div>
									</div>

									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">
												3. Post-Installation Linux Permissions
											</h3>
											<p class="">
												Add your system user to the <code>docker</code> security group to run
												commands without needing <code>sudo</code> privileges:
											</p>
											<div
												class="relative mt-2 rounded-lg bg-slate-900 p-3 font-mono text-slate-100"
											>
												<button
													class="absolute top-2 right-2 text-sm text-slate-400 hover:text-white"
													onclick={() => copyCode('sudo usermod -aG docker $USER\nnewgrp docker')}
													>Copy</button
												>
												sudo usermod -aG docker $USER<br />
												newgrp docker
											</div>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">4. Verifying Engine Status</h3>
											<p class="">Check configuration details and client connectivity:</p>
											<div
												class="relative mt-2 rounded-lg bg-slate-900 p-3 font-mono text-slate-100"
											>
												<button
													class="absolute top-2 right-2 text-sm text-slate-400 hover:text-white"
													onclick={() => copyCode('docker version\ndocker info')}>Copy</button
												>
												docker version<br />
												docker info
											</div>
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Security Note: Members of the 'docker' group have root-equivalent access to the host
								system.
							</div>
						</div>

						<!-- SLIDE 12: DOCKERFILE -> IMAGE -> CONTAINER ANIMATION -->
					{:else if currentSlide === 12}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Interactive Lifecycle Flow</span
								>
							</div>

							<div class="my-auto space-y-4">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Dockerfile → Image → Container
								</h2>

								<div class="flex items-stretch justify-between gap-4 pt-2">
									<!-- Column 1: Source (Dockerfile) -->
									<div
										class="flex w-[30%] flex-col justify-between rounded-2xl border p-4 transition-all {lifecycleStep ===
										'dockerfile'
											? 'scale-105 border-blue-500 bg-blue-50/30 shadow-md'
											: 'border-slate-200 bg-white shadow-sm'}"
									>
										<div class="space-y-1">
											<span class="text-sm font-bold text-slate-400 uppercase">Step 1: Source</span>
											<h3 class="text-base font-bold text-slate-800">Dockerfile</h3>
										</div>
										<pre
											class="mt-3 rounded-xl bg-slate-900 p-4 font-mono text-slate-300 shadow-inner select-text">
<span class="font-bold text-purple-400">FROM</span> alpine:3.18
<span class="font-bold text-purple-400">RUN</span> apk add --no-cache nodejs
<span class="font-bold text-purple-400">WORKDIR</span> /app
<span class="font-bold text-purple-400">COPY</span> . .
<span class="font-bold text-purple-400">CMD</span> ["node", "app.js"]
										</pre>
									</div>

									<!-- Arrow -->
									<div class="flex items-center justify-center text-slate-300">
										<svg
											xmlns="http://www.w3.org/2000/svg"
											width="32"
											height="32"
											viewBox="0 0 24 24"
											fill="none"
											stroke="currentColor"
											stroke-width="2"
											stroke-linecap="round"
											stroke-linejoin="round"
											><line x1="5" y1="12" x2="19" y2="12"></line><polyline
												points="12 5 19 12 12 19"
											></polyline></svg
										>
									</div>

									<!-- Column 2: Build Output (Image) -->
									<div
										class="flex w-[30%] flex-col justify-between rounded-2xl border p-4 transition-all {lifecycleStep ===
											'build' || lifecycleStep === 'image'
											? 'scale-105 border-blue-500 bg-blue-50/30 shadow-md'
											: 'border-slate-200 bg-white shadow-sm'}"
									>
										<div class="space-y-1">
											<span class="text-sm font-bold text-slate-400 uppercase"
												>Step 2: Template</span
											>
											<h3 class="text-base font-bold text-slate-800">Docker Image</h3>
										</div>
										<div class="flex flex-col gap-1 py-4 font-mono text-slate-200">
											<div class="relative rounded-xl bg-slate-700 p-3 text-center">
												L5: node app.js (CMD)
											</div>
											<div class="relative rounded-xl bg-slate-700 p-3 text-center">
												L4: source files (COPY)
											</div>
											<div class="relative rounded-xl bg-slate-700 p-3 text-center">
												L3: Packages (RUN)
											</div>
											<div class="relative rounded-xl bg-slate-700 p-3 text-center">
												L2: alpine:3.18 (FROM)
											</div>
										</div>
									</div>

									<!-- Arrow -->
									<div class="flex items-center justify-center text-slate-300">
										<svg
											xmlns="http://www.w3.org/2000/svg"
											width="32"
											height="32"
											viewBox="0 0 24 24"
											fill="none"
											stroke="currentColor"
											stroke-width="2"
											stroke-linecap="round"
											stroke-linejoin="round"
											><line x1="5" y1="12" x2="19" y2="12"></line><polyline
												points="12 5 19 12 12 19"
											></polyline></svg
										>
									</div>

									<!-- Column 3: Runtime Instance (Container) -->
									<div
										class="flex w-[30%] flex-col justify-between rounded-2xl border p-4 transition-all {lifecycleStep ===
											'run' || lifecycleStep === 'container'
											? 'scale-105 border-blue-500 bg-blue-50/30 shadow-md'
											: 'border-slate-200 bg-white shadow-sm'}"
									>
										<div class="space-y-1">
											<span class="text-sm font-bold text-slate-400 uppercase">Step 3: Process</span
											>
											<h3 class="text-base font-bold text-slate-800">Running Container</h3>
										</div>
										<div
											class="flex flex-col gap-1 py-2 text-center font-mono font-bold text-white"
										>
											<!-- Container Writable Layer -->
											<div class="relative rounded-lg bg-emerald-500 p-3">Writable Layer (R/W)</div>
											<!-- Base Image Stack -->
											<div class="relative rounded-xl bg-slate-800 p-3">L5: node app.js</div>
											<div class="relative rounded-xl bg-slate-800 p-3">L4: source files</div>
											<div class="relative rounded-xl bg-slate-800 p-3">L3: Packages</div>
											<div class="relative rounded-xl bg-slate-800 p-3">L2: alpine:3.18</div>
										</div>
									</div>
								</div>
							</div>

							<div class="flex items-center justify-between text-sm text-slate-400">
								<span
									>Animation loops through: Definition (Dockerfile) → Compilation (Image Layers) →
									Execution (Container instance)</span
								>
								<div class="flex gap-2">
									<button
										class="rounded border border-slate-200 px-2 py-0.5 hover:bg-slate-50"
										onclick={() => {
											lifecycleStep = 'dockerfile';
											startLifecycleLoop();
										}}>Auto Loop</button
									>
									<button
										class="rounded border border-slate-200 px-2 py-0.5 hover:bg-slate-50"
										onclick={() => {
											if (lifecycleInterval) clearInterval(lifecycleInterval);
											lifecycleStep = 'dockerfile';
										}}>Step 1</button
									>
									<button
										class="rounded border border-slate-200 px-2 py-0.5 hover:bg-slate-50"
										onclick={() => {
											if (lifecycleInterval) clearInterval(lifecycleInterval);
											lifecycleStep = 'image';
										}}>Step 2</button
									>
									<button
										class="rounded border border-slate-200 px-2 py-0.5 hover:bg-slate-50"
										onclick={() => {
											if (lifecycleInterval) clearInterval(lifecycleInterval);
											lifecycleStep = 'container';
										}}>Step 3</button
									>
								</div>
							</div>
						</div>

						<!-- SLIDE 13: THE ANATOMY OF A DOCKERFILE -->
					{:else if currentSlide === 13}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker Basics</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Anatomy of a Dockerfile
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-2">
									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">FROM (Set Base Image)</h3>
											<p class="">
												Specifies the starting container image. Best practice is to use specific tag
												references (e.g. <code>python:3.9-slim</code>) instead of mutable ones like
												<code>latest</code>.
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">WORKDIR (Set Working Directory)</h3>
											<p class="">
												Sets the path inside the container filesystem for all subsequent commands
												(RUN, CMD, COPY). Creates the directory if it does not exist.
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">COPY (Mount Files)</h3>
											<p class="">
												Copies files or directories from the local build host system into the
												container's relative virtual directories.
											</p>
										</div>
									</div>

									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">RUN (Build execution steps)</h3>
											<p class="">
												Runs commands inside the container during build phase. Each execution
												creates a new cached commit layer (e.g. <code>RUN npm install</code>).
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">EXPOSE (Port Documenting)</h3>
											<p class="">
												A metadata directive documenting what port the application server intends to
												bind to. Does not map the port automatically (requires host mapping flags).
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">
												CMD vs. ENTRYPOINT (Execution Command)
											</h3>
											<p class="">
												<code>ENTRYPOINT</code> defines the default executable binary, while
												<code>CMD</code> lists default arguments which can be overridden by users at startup
												CLI.
											</p>
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Every Dockerfile instruction results in an OCI-compliant cached image layer.
							</div>
						</div>

						<!-- SLIDE 14: PRACTICAL DOCKERFILE FLASK EXAMPLE -->
					{:else if currentSlide === 14}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Dockerfile Deep-Dive</span
								>
							</div>

							<div class="my-auto grid grid-cols-2 items-stretch gap-8">
								<!-- Code View -->
								<div
									class="flex flex-col justify-between rounded-2xl bg-slate-900 p-6 text-slate-200"
								>
									<div
										class="mb-3 flex items-center justify-between border-b border-slate-800 pb-3 font-mono text-sm text-slate-400"
									>
										<span>Dockerfile (Python Flask Application)</span>
										<button
											class="hover:text-white"
											onclick={() =>
												copyCode(
													`FROM python:3.9-slim\nWORKDIR /app\nCOPY requirements.txt requirements.txt\nRUN pip install --no-cache-dir -r requirements.txt\nCOPY . .\nENV FLASK_APP=app.py\nEXPOSE 5000\nCMD ["flask", "run", "--host=0.0.0.0"]`
												)}>Copy</button
										>
									</div>
									<pre class="font-mono">
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'from'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'from')}
											onclick={() => (activeFlag = 'from')}
											onfocus={() => (activeFlag = 'from')}
											><span class="font-bold text-purple-400">FROM</span> python:3.9-slim</button
										>
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'workdir'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'workdir')}
											onclick={() => (activeFlag = 'workdir')}
											onfocus={() => (activeFlag = 'workdir')}
											><span class="font-bold text-purple-400">WORKDIR</span> /app</button
										>
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'copy1'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'copy1')}
											onclick={() => (activeFlag = 'copy1')}
											onfocus={() => (activeFlag = 'copy1')}
											><span class="font-bold text-purple-400">COPY</span
											> requirements.txt requirements.txt</button
										>
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'run'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'run')}
											onclick={() => (activeFlag = 'run')}
											onfocus={() => (activeFlag = 'run')}
											><span class="font-bold text-purple-400">RUN</span
											> pip install --no-cache-dir -r requirements.txt</button
										>
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'copy2'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'copy2')}
											onclick={() => (activeFlag = 'copy2')}
											onfocus={() => (activeFlag = 'copy2')}
											><span class="font-bold text-purple-400">COPY</span> . .</button
										>
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'env'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'env')}
											onclick={() => (activeFlag = 'env')}
											onfocus={() => (activeFlag = 'env')}
											><span class="font-bold text-purple-400">ENV</span> FLASK_APP=app.py</button
										>
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'expose'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'expose')}
											onclick={() => (activeFlag = 'expose')}
											onfocus={() => (activeFlag = 'expose')}
											><span class="font-bold text-purple-400">EXPOSE</span> 5000</button
										>
											
<button
											class="cursor-pointer rounded transition-all hover:bg-slate-800 {activeFlag ===
											'cmd'
												? 'bg-slate-850 bg-slate-800'
												: ''}"
											onmouseover={() => (activeFlag = 'cmd')}
											onclick={() => (activeFlag = 'cmd')}
											onfocus={() => (activeFlag = 'cmd')}
											><span class="font-bold text-purple-400">CMD</span
											> ["flask", "run", "--host=0.0.0.0"]</button
										>
									</pre>
								</div>

								<!-- Line Explanations -->
								<div
									class="flex flex-col justify-center space-y-4 rounded-2xl border border-slate-100 bg-slate-50 p-6"
								>
									{#if activeFlag === 'from'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">FROM python:3.9-slim</h4>
											<p class="">
												Sets the official Debian-based, Python-minimized runtime template as base.
												Reduces the final container footprint by excluding bulk utilities.
											</p>
										</div>
									{:else if activeFlag === 'workdir'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">WORKDIR /app</h4>
											<p class="">
												Defines the working environment root directory. All subsequent copy
												operations and execution run configurations execute inside <code>/app</code> on
												the virtual runtime storage.
											</p>
										</div>
									{:else if activeFlag === 'copy1'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">
												COPY requirements.txt requirements.txt
											</h4>
											<p class="">
												Copies dependency files before importing source files. By keeping dependency
												installs in a distinct layer, Docker avoids re-running expensive package
												downloads when app code is edited.
											</p>
										</div>
									{:else if activeFlag === 'run'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">RUN pip install --no-cache-dir ...</h4>
											<p class="">
												Installs required packages into the image. The <code>--no-cache-dir</code> argument
												stops pip from saving download packages inside container, keeping the final container
												image lightweight.
											</p>
										</div>
									{:else if activeFlag === 'copy2'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">COPY . .</h4>
											<p class="">
												Copies all local directories and code files into the container. This is run
												after dependency installation to maximize layer caching efficiency.
											</p>
										</div>
									{:else if activeFlag === 'env'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">ENV FLASK_APP=app.py</h4>
											<p class="">
												Declares environment variables that persist inside the container runtime
												environment, allowing the startup process to discover the Flask entry
												script.
											</p>
										</div>
									{:else if activeFlag === 'expose'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">EXPOSE 5000</h4>
											<p class="">
												Documents target execution port (5000). Crucial metadata for operations and
												kubernetes node routing scripts.
											</p>
										</div>
									{:else if activeFlag === 'cmd'}
										<div in:fade={{ duration: 100 }} class="space-y-2">
											<h4 class="font-bold text-slate-800">
												CMD ["flask", "run", "--host=0.0.0.0"]
											</h4>
											<p class="">
												Default container execution process. Overriding the host parameter to <code
													>0.0.0.0</code
												> binds the server to all network interfaces, exposing the app outside the container's
												isolated namespace.
											</p>
										</div>
									{:else}
										<div class="text-center text-sm text-slate-400 italic">
											Hover over any line in the Dockerfile on the left to see its purpose and
											caching details.
										</div>
									{/if}
								</div>
							</div>
							<div class="mt-2 text-sm">
								Always separate dependencies (RUN) from source code updates (COPY) to leverage Layer
								Caching.
							</div>
						</div>

						<!-- SLIDE 15: DOCKER CLI RUN BREAKDOWN -->
					{:else if currentSlide === 15}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker CLI</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Running Containers: <code>docker run</code>
								</h2>

								<div
									class="relative flex items-center justify-between rounded-2xl bg-slate-900 p-5 font-mono text-slate-200"
								>
									<button
										class="absolute top-3 right-4 text-sm text-slate-400 hover:text-white"
										onclick={() =>
											copyCode(
												'docker run -d -p 8080:80 -v web_data:/usr/share/nginx/html --name webserver nginx:alpine'
											)}>Copy</button
									>
									<span class="">
										<span class="text-blue-400">docker run</span>
										<!-- svelte-ignore a11y_mouse_events_have_key_events -->
										<span
											role="button"
											tabindex="0"
											class="cursor-help rounded px-0.5 font-bold text-emerald-400 transition-all hover:bg-slate-800"
											onmouseover={() => (activeFlag = 'd')}
											onfocus={() => (activeFlag = 'd')}>-d</span
										>
										<!-- svelte-ignore a11y_mouse_events_have_key_events -->
										<span
											role="button"
											tabindex="0"
											class="cursor-help rounded px-0.5 font-bold text-amber-400 transition-all hover:bg-slate-800"
											onmouseover={() => (activeFlag = 'p')}
											onfocus={() => (activeFlag = 'p')}>-p 8080:80</span
										>
										<!-- svelte-ignore a11y_mouse_events_have_key_events -->
										<span
											role="button"
											tabindex="0"
											class="cursor-help rounded px-0.5 font-bold text-purple-400 transition-all hover:bg-slate-800"
											onmouseover={() => (activeFlag = 'v')}
											onfocus={() => (activeFlag = 'v')}>-v web_data:/usr/share/nginx/html</span
										>
										<!-- svelte-ignore a11y_mouse_events_have_key_events -->
										<span
											role="button"
											tabindex="0"
											class="cursor-help rounded px-0.5 font-bold text-cyan-400 transition-all hover:bg-slate-800"
											onmouseover={() => (activeFlag = 'name')}
											onfocus={() => (activeFlag = 'name')}>--name webserver</span
										>
										<span class="text-sm text-slate-400">nginx:alpine</span>
									</span>
								</div>

								<!-- Interactive details zone -->
								<div
									class="flex h-32 flex-col justify-center rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									{#if activeFlag === 'd'}
										<div in:fade={{ duration: 100 }} class="space-y-1.5">
											<h4 class="font-bold text-slate-800">Detached Mode (-d)</h4>
											<p class="">
												Runs the container process asynchronously in the background. The terminal
												control remains with the host user, and the container ID is returned.
											</p>
										</div>
									{:else if activeFlag === 'p'}
										<div in:fade={{ duration: 100 }} class="space-y-1.5">
											<h4 class="font-bold text-slate-800">Port Mapping (-p host:container)</h4>
											<p class="">
												Binds host system interface port <code>8080</code> directly to container
												internal listening port <code>80</code>, allowing external user traffic to
												reach the web server.
											</p>
										</div>
									{:else if activeFlag === 'v'}
										<div in:fade={{ duration: 100 }} class="space-y-1.5">
											<h4 class="font-bold text-slate-800">
												Volume Mount (-v host_path:container_path)
											</h4>
											<p class="">
												Mounts a named storage volume (<code>web_data</code>) to container
												directory. Any data written persists even after the container instance is
												deleted.
											</p>
										</div>
									{:else if activeFlag === 'name'}
										<div in:fade={{ duration: 100 }} class="space-y-1.5">
											<h4 class="font-bold text-slate-800">Container Naming (--name)</h4>
											<p class="">
												Assigns a human-readable identifier (<code>webserver</code>) to the
												instance, replacing random hashes for reference in start, stop, and logs
												operations.
											</p>
										</div>
									{:else}
										<div class="text-center text-sm text-slate-400 italic">
											Hover over the command flags in the black block above to see a detailed
											explanation of each parameter.
										</div>
									{/if}
								</div>
							</div>
							<div class="mt-2 text-sm">
								Example runs a persistent background Nginx server with external routing.
							</div>
						</div>

						<!-- SLIDE 16: DOCKER CLI MANAGING CONTAINERS -->
					{:else if currentSlide === 16}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker CLI</span
								>
							</div>

							<div class="my-auto space-y-4">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Managing Containers
								</h2>

								<div class="grid grid-cols-2 gap-4 pt-2">
									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker ps</span>
											<span class="font-mono text-sm text-slate-400">List status</span>
										</div>
										<p class="">
											Lists active running containers. Add the <code>-a</code> flag (<code
												>docker ps -a</code
											>) to display all container instances registered on the engine, including
											stopped ones.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker stop & start</span>
											<span class="font-mono text-sm text-slate-400">Power cycle</span>
										</div>
										<p class="">
											<code>stop</code> sends a <code>SIGTERM</code> signal to the main running
											process, gracefully stopping execution before terminating. <code>start</code> boots
											a stopped container.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker logs</span>
											<span class="font-mono text-sm text-slate-400">Debugging</span>
										</div>
										<p class="">
											Fetches execution logs from STDOUT/STDERR. Add the <code>-f</code> flag (<code
												>docker logs -f app</code
											>) to stream logs live to your terminal screen.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker exec</span>
											<span class="font-mono text-sm text-slate-400">Access shell</span>
										</div>
										<p class="">
											Runs a new process inside an active container. Executing <code
												>docker exec -it app bash</code
											> spawns an interactive bash terminal inside the running container.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								CLI controls interface with dockerd daemon over local UNIX sockets.
							</div>
						</div>

						<!-- SLIDE 17: DOCKER CLI MANAGING IMAGES -->
					{:else if currentSlide === 17}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker CLI</span
								>
							</div>

							<div class="my-auto space-y-4">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">Managing Images</h2>

								<div class="grid grid-cols-2 gap-4 pt-2">
									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600"
												>docker build -t name:tag .</span
											>
											<span class="font-mono text-sm font-bold text-slate-400">Build image</span>
										</div>
										<p class="">
											Compiles a Dockerfile. <code>-t</code> applies name tags. The final
											<code>.</code> points to the local directory context containing source code.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker pull & push</span>
											<span class="font-mono text-sm font-bold text-slate-400">Transfer</span>
										</div>
										<p class="">
											<code>pull</code> downloads images from default registry. <code>push</code> uploads
											tagged local images to registry (requires authentication).
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker images</span>
											<span class="font-mono text-sm text-slate-400">List cache</span>
										</div>
										<p class="">
											Lists all compiled or pulled images stored locally on your machine, including
											image ID, tags, creation age, and disk size.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker rmi</span>
											<span class="font-mono text-sm text-slate-400">Remove image</span>
										</div>
										<p class="">
											Deletes local cached images. You cannot delete an image if it is currently
											referenced by running or stopped containers.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Build once, ship anywhere. Image sharing relies on registries.
							</div>
						</div>

						<!-- SLIDE 18: DOCKER CLI STORAGE & NETWORKING -->
					{:else if currentSlide === 18}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker CLI</span
								>
							</div>

							<div class="my-auto space-y-4">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Volumes & Networking Commands
								</h2>

								<div class="grid grid-cols-2 gap-4 pt-2">
									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<h3 class="font-mono font-bold text-slate-800">Persistent Volumes</h3>
										<p class="">
											Volumes store files outside the container's UnionFS filesystem layer, making
											data persistent and accessible by other containers.
										</p>
										<div class="space-y-0.5 rounded-xl bg-slate-900 p-2 font-mono text-slate-300">
											<div>docker volume create app_data</div>
											<div>docker volume ls</div>
											<div>docker volume inspect app_data</div>
										</div>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<h3 class="font-mono font-bold text-slate-800">Container Networks</h3>
										<p class="">
											Docker creates isolated virtual networks on the host. Containers connected to
											the same network can discover and talk to each other using their container
											names as DNS.
										</p>
										<div class="space-y-0.5 rounded-xl bg-slate-900 p-2 font-mono text-slate-300">
											<div>docker network create app_net</div>
											<div>docker network ls</div>
											<div>docker network connect app_net my-app</div>
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								By default, Docker uses the 'bridge' driver for local container networks.
							</div>
						</div>

						<!-- SLIDE 19: DOCKER RUN PRACTICAL LAB -->
					{:else if currentSlide === 19}
						<div class="flex h-full flex-col justify-between">
							<!-- Header -->
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-500 uppercase"
									>Docker CLI &bull; Practical Lab Module</span
								>
							</div>

							<!-- Main Content -->
							<div class="my-auto space-y-4">
								<div class="flex items-center justify-between">
									<h2 class="text-3xl font-bold tracking-tight text-slate-900">
										Registry Deployment &amp; Custom Image
									</h2>
								</div>
								<p class="max-w-3xl text-base text-slate-700">
									Master container orchestration fundamentals by first deploying production-ready
									registry images instantly, then your own custom container specifications using
									standard Dockerfiles.
								</p>

								<!-- Interactive Dual Lab Container -->
								<div class="grid grid-cols-2 gap-6">
									<!-- Left Side: Official Registry Deployment -->
									<div
										class="flex flex-col justify-between space-y-3 rounded-2xl border border-slate-200 bg-slate-50 p-5"
									>
										<div>
											<div class="mb-2 flex items-center justify-between">
												<h3 class="text-lg font-bold text-slate-900">
													1. Instant Registry Deployment
												</h3>

												<!-- Tool Switcher Tabs -->
												<div class="flex space-x-1 rounded-lg bg-slate-200 p-1 font-mono text-xs">
													<button
														class="rounded px-2 py-0.5 transition-colors {activeTool === 'kuma'
															? 'bg-white font-semibold text-slate-900 shadow-sm'
															: 'text-slate-700 hover:text-slate-900'}"
														onclick={() => (activeTool = 'kuma')}>Uptime Kuma</button
													>
													<button
														class="rounded px-2 py-0.5 transition-colors {activeTool === 'vault'
															? 'bg-white font-semibold text-slate-900 shadow-sm'
															: 'text-slate-700 hover:text-slate-900'}"
														onclick={() => (activeTool = 'vault')}>Vaultwarden</button
													>
													<button
														class="rounded px-2 py-0.5 transition-colors {activeTool === 'portainer'
															? 'bg-white font-semibold text-slate-900 shadow-sm'
															: 'text-slate-700 hover:text-slate-900'}"
														onclick={() => (activeTool = 'portainer')}>Portainer</button
													>
													<button
														class="rounded px-2 py-0.5 transition-colors {activeTool === 'gator'
															? 'bg-white font-semibold text-slate-900 shadow-sm'
															: 'text-slate-700 hover:text-slate-900'}"
														onclick={() => (activeTool = 'gator')}>FileGator</button
													>
												</div>
											</div>

											<p class="mb-2 text-sm text-slate-700">
												Launch fully configured enterprise infrastructure directly from public
												registries with integrated data persistence and automatic service recovery:
											</p>
										</div>

										<!-- Dynamic Tool Content Box -->
										<div
											class="relative rounded-xl bg-slate-900 p-4 font-mono text-sm text-slate-100"
										>
											{#if activeTool === 'kuma'}
												<div>
													<div
														class="mb-2 flex items-center justify-between border-b border-slate-800 pb-1 text-xs text-slate-300"
													>
														<span>Uptime Kuma (Monitoring Dashboard)</span>
														<button
															class="text-slate-300 transition-colors hover:text-white"
															onclick={() =>
																copyCode(
																	'docker run -d -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma --restart=always louislam/uptime-kuma:1'
																)}>Copy</button
														>
													</div>
													<pre class="overflow-x-auto text-slate-100"><code
															><span class="text-blue-400">docker</span
															> run -d -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1</code
														></pre>
												</div>
											{:else if activeTool === 'vault'}
												<div>
													<div
														class="mb-2 flex items-center justify-between border-b border-slate-800 pb-1 text-xs text-slate-300"
													>
														<span>Vaultwarden (Password Manager)</span>
														<button
															class="text-slate-300 transition-colors hover:text-white"
															onclick={() =>
																copyCode(
																	'docker run -d -p 8080:80 -v vw-data:/data --name vaultwarden --restart=always vaultwarden/server:latest'
																)}>Copy</button
														>
													</div>
													<pre class="overflow-x-auto text-slate-100"><code
															><span class="text-blue-400">docker</span
															> run -d -p 8080:80 -v vw-data:/data --name vaultwarden vaultwarden/server:latest</code
														></pre>
												</div>
											{:else if activeTool === 'portainer'}
												<div>
													<div
														class="mb-2 flex items-center justify-between border-b border-slate-800 pb-1 text-xs text-slate-300"
													>
														<span>Portainer CE (Container Management GUI)</span>
														<button
															class="text-slate-300 transition-colors hover:text-white"
															onclick={() =>
																copyCode(
																	'docker run -d -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest'
																)}>Copy</button
														>
													</div>
													<pre class="overflow-x-auto text-slate-100"><code
															><span class="text-blue-400">docker</span
															> run -d -p 9443:9443 -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer-ce:latest</code
														></pre>
												</div>
											{:else}
												<div>
													<div
														class="mb-2 flex items-center justify-between border-b border-slate-800 pb-1 text-xs text-slate-300"
													>
														<span>FileGator (Web File Management)</span>
														<button
															class="text-slate-300 transition-colors hover:text-white"
															onclick={() =>
																copyCode(
																	'docker run -d -p 8081:80 --name filegator filegator/filegator:latest'
																)}>Copy</button
														>
													</div>
													<pre class="overflow-x-auto text-slate-100"><code
															><span class="text-blue-400">docker</span
															> run -d -p 8081:80 --name filegator filegator/filegator:latest</code
														></pre>
												</div>
											{/if}
										</div>

										<!-- Footer Info Box -->
										<div
											class="space-y-1 rounded-lg border border-blue-200 bg-blue-50 p-3 text-xs text-slate-800"
										>
											<div class="font-bold text-blue-900">Operational Insight:</div>
											<div>
												Leverages volume flags (<code>-v</code>) for data persistence and port
												bindings (<code>-p</code>) for instant browser accessibility.
											</div>
										</div>
									</div>

									<!-- Right Side: Custom Dockerfile & Python Web Microservice App -->
									<div
										class="flex flex-col justify-between space-y-3 rounded-2xl border border-slate-200 bg-slate-50 p-5"
									>
										<div>
											<div class="mb-2 flex items-center justify-between">
												<h3 class="text-lg font-bold text-slate-900">
													2. Custom Application Architecture
												</h3>

												<!-- Svelte Reactive Tab Switcher -->
												<div class="flex space-x-1 rounded-lg bg-slate-200 p-1 font-mono text-xs">
													<button
														class="rounded-md px-2.5 py-1 transition-colors {activeDockerLabTab ===
														'df'
															? 'bg-white font-semibold text-slate-900 shadow-sm'
															: 'text-slate-700 hover:text-slate-900'}"
														onclick={() => (activeDockerLabTab = 'df')}>Dockerfile</button
													>
													<button
														class="rounded-md px-2.5 py-1 transition-colors {activeDockerLabTab ===
														'app'
															? 'bg-white font-semibold text-slate-900 shadow-sm'
															: 'text-slate-700 hover:text-slate-900'}"
														onclick={() => (activeDockerLabTab = 'app')}>app.py</button
													>
												</div>
											</div>

											<p class="mb-2 text-sm text-slate-700">
												Package custom source code and lightweight runtime dependencies into an
												immutable production microservice:
											</p>
										</div>

										<!-- Code View Box with Svelte Conditional Rendering -->
										<div
											class="relative rounded-xl bg-slate-900 p-4 font-mono text-xs text-slate-100"
										>
											{#if activeDockerLabTab === 'df'}
												<div>
													<div
														class="mb-2 flex items-center justify-between border-b border-slate-800 pb-1 text-xs text-slate-300"
													>
														<span>Dockerfile Specification</span>
														<button
															class="text-slate-300 transition-colors hover:text-white"
															onclick={() =>
																copyCode(
																	'FROM python:3.11-slim\nWORKDIR /app\nCOPY app.py .\nRUN pip install flask\nEXPOSE 5000\nCMD ["python", "app.py"]'
																)}>Copy</button
														>
													</div>
													<pre class="overflow-x-auto leading-relaxed text-slate-100"><code
															><span class="font-bold text-purple-400">FROM</span> python:3.11-slim
<span class="font-bold text-blue-400">WORKDIR</span> /app
<span class="font-bold text-blue-400">COPY</span> app.py .
<span class="font-bold text-emerald-400">RUN</span> pip install flask
<span class="font-bold text-amber-400">EXPOSE</span> 5000
<span class="font-bold text-rose-400">CMD</span> ["python", "app.py"]</code
														></pre>
												</div>
											{:else}
												<div>
													<div
														class="mb-2 flex items-center justify-between border-b border-slate-800 pb-1 text-xs text-slate-300"
													>
														<span>app.py (Flask Microservice)</span>
														<button
															class="text-slate-300 transition-colors hover:text-white"
															onclick={() =>
																copyCode(
																	'from flask import Flask\nimport socket\n\napp = Flask(__name__)\n\n@app.route("/")\ndef home():\n    return f"<h1>Containerized Python Microservice</h1><p>Hostname: {socket.gethostname()}</p>"\n\nif __name__ == "__main__":\n    app.run(host="0.0.0.0", port=5000)'
																)}>Copy</button
														>
													</div>
													<pre class="overflow-x-auto leading-relaxed text-slate-100"><code
															><span class="text-purple-400">from</span> flask <span
																class="text-purple-400">import</span
															> Flask
<span class="text-purple-400">import</span> socket

app = Flask(__name__)

<span class="text-blue-400">@app.route</span>(<span class="text-emerald-300">"/"</span>)
<span class="text-purple-400">def</span> <span class="text-yellow-300">home</span>():
    <span class="text-purple-400">return</span> <span class="text-emerald-300"
																>f"&lt;h1&gt;Python Microservice&lt;/h1&gt;&lt;p&gt;ID: &#123;socket.gethostname()&#125;&lt;/p&gt;"</span
															>

<span class="text-purple-400">if</span> __name__ == <span class="text-emerald-300">"__main__"</span
															>:
    app.run(host=<span class="text-emerald-300">"0.0.0.0"</span>, port=<span class="text-amber-300"
																>5000</span
															>)</code
														></pre>
												</div>
											{/if}
										</div>

										<!-- Build & Run command section -->
										<div class="space-y-2">
											<div
												class="relative rounded-xl bg-slate-900 p-3 font-mono text-xs text-slate-100"
											>
												<div
													class="mb-1 flex items-center justify-between border-b border-slate-800 pb-1 text-[10px] text-slate-300"
												>
													<span>Compilation &amp; Execution Pipeline</span>
													<button
														class="text-slate-300 transition-colors hover:text-white"
														onclick={() =>
															copyCode(
																'docker build -t python-microservice . && docker run -d -p 5000:5000 --name custom-flask-app python-microservice'
															)}>Copy</button
													>
												</div>
												<pre class="overflow-x-auto text-slate-100"><code
														><span class="text-blue-400">docker</span
														> build -t python-microservice . && <span class="text-blue-400"
															>docker</span
														> run -d -p 5000:5000 --name custom-flask-app python-microservice</code
													></pre>
											</div>

											<!-- Footer Info Box -->
											<div
												class="space-y-1 rounded-lg border border-emerald-200 bg-emerald-50 p-3 text-xs text-slate-800"
											>
												<div class="font-bold text-emerald-900">Architecture Workflow:</div>
												<div>
													Builds an immutable layer stack using explicit instruction layers, mapping
													host port <code>5000</code> to internal server execution.
												</div>
											</div>
										</div>
									</div>
								</div>
							</div>

							<!-- Footer note -->
							<div class="text-sm font-medium text-slate-700">
								Verify running instances seamlessly via browser access points (<code
									class="rounded bg-slate-100 px-1.5 py-0.5 font-mono font-semibold text-slate-900"
									>http://localhost:3001</code
								>
								or
								<code
									class="rounded bg-slate-100 px-1.5 py-0.5 font-mono font-semibold text-slate-900"
									>http://localhost:5000</code
								>).
							</div>
						</div>

						<!-- SLIDE 20: INTRODUCTION TO DOCKER COMPOSE -->
					{:else if currentSlide === 20}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker Compose</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									What is Docker Compose?
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-blue-500 bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Compose is a tool for defining and running multi-container Docker applications.
									With Compose, you use a YAML file to configure your application's services."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Docker Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Declarative YAML Stack</h3>
										<p class="">
											Define all your services (database, APIs, cache, frontend), networks, and
											volumes in a single <code>docker-compose.yml</code> file.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Single Command Setup</h3>
										<p class="">
											Instead of manually writing long terminal scripts to link containers, run a
											single command (<code>docker compose up</code>) to start the whole stack.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Local DNS Discovery</h3>
										<p class="">
											Compose automatically configures a default network. Services can discover and
											talk to each other using their service names as hostnames.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Standardizes environments for development, testing, and CI/CD pipelines.
							</div>
						</div>

						<!-- SLIDE 21: PRACTICAL COMPOSE CONFIGURATION -->
					{:else if currentSlide === 21}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker Compose</span
								>
							</div>

							<div class="my-auto grid grid-cols-5 items-stretch gap-6">
								<!-- Code View -->
								<div
									class="col-span-3 flex flex-col justify-between rounded-2xl bg-slate-900 p-4 text-slate-200"
								>
									<div
										class="mb-1 flex items-center justify-between border-b border-slate-800 pb-1 font-mono text-sm text-slate-400"
									>
										<span>docker-compose.yml (Flask + PostgreSQL)</span>
										<button
											class="hover:text-white"
											onclick={() =>
												copyCode(
													`version: '3.8'\nservices:\n  web:\n    build: .\n    ports:\n      - "5000:5000"\n    environment:\n      - DATABASE_URL=postgresql://user:pass@db:5432/flaskdb\n    depends_on:\n      - db\n  db:\n    image: postgres:15-alpine\n    environment:\n      - POSTGRES_USER=user\n      - POSTGRES_PASSWORD=pass\n      - POSTGRES_DB=flaskdb\n    volumes:\n      - db_data:/var/lib/postgresql/data\nvolumes:\n  db_data:`
												)}>Copy</button
										>
									</div>
									<pre class="space-y-0.5 font-mono leading-normal select-text">
version: '3.8'
services:
  <span class="text-blue-400">web:</span>
    build: .
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://user:pass@<span class="font-bold text-emerald-400">db</span
										>:5432/flaskdb
    <span class="font-bold text-amber-400">depends_on:</span>
      - db
  <span class="font-bold text-emerald-400">db:</span>
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=flaskdb
    volumes:
      - <span class="text-purple-400">db_data:</span>/var/lib/postgresql/data
volumes:
  <span class="text-purple-400">db_data:</span></pre>
								</div>

								<!-- Explanations -->
								<div
									class="col-span-2 flex flex-col justify-center space-y-4 rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									<div class="space-y-1.5">
										<h4 class="font-bold text-slate-800">Automatic DNS Discovery</h4>
										<p class="">
											The web app service connects to the database using the hostname <code>db</code
											> (resolved to the database container's IP by Docker's internal DNS).
										</p>
									</div>
									<div class="space-y-1.5">
										<h4 class="font-bold text-slate-800">depends_on Directive</h4>
										<p class="">
											Defines startup order. The <code>db</code> service is started before the
											<code>web</code> container is launched.
										</p>
									</div>
									<div class="space-y-1.5">
										<h4 class="font-bold text-slate-800">Persistent Named Volumes</h4>
										<p class="">
											Maps <code>db_data</code> volume to PostgreSQL's storage directory. Database records
											survive container restarts and updates.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Run 'docker compose up -d' to start this entire multi-container stack in the
								background.
							</div>
						</div>

						<!-- SLIDE 22: DOCKER COMPOSE CLI COMMANDS -->
					{:else if currentSlide === 22}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Docker Compose CLI</span
								>
							</div>

							<div class="my-auto space-y-4">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Docker Compose CLI Commands
								</h2>

								<div class="grid grid-cols-2 gap-4 pt-2">
									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker compose up</span>
											<span class="font-mono text-sm text-slate-400">Build & Start</span>
										</div>
										<p class="">
											Builds, creates, and starts all services in the YAML file. Add the <code
												>-d</code
											>
											flag (<code>docker compose up -d</code>) to run the stack in the background.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker compose down</span>
											<span class="font-mono text-sm text-slate-400">Stop & Clean</span>
										</div>
										<p class="">
											Stops and removes all containers and networks created by <code>up</code>. Add
											the <code>-v</code> flag to remove named volumes and clean data.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker compose logs</span>
											<span class="font-mono text-sm text-slate-400">Aggregate View</span>
										</div>
										<p class="">
											Combines and shows logs from all running services with color-coded tags. Use <code
												>docker compose logs -f web</code
											> to tail a specific service's output.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">docker compose ps</span>
											<span class="font-mono text-sm font-bold text-slate-400">List stack</span>
										</div>
										<p class="">
											Lists status and details of all containers associated with the compose file.
											Shows state, port mappings, and commands.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Compose commands must be run from the directory containing the docker-compose.yml
								file.
							</div>
						</div>

						<!-- SLIDE 19: EXPRESS & POSTGRESQL COMPOSE PRACTICAL LAB -->
					{:else if currentSlide === 23}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#2496ED]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Practical Lab</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Running Node.js &amp; PostgreSQL via Docker Compose
								</h2>
								<p class="max-w-3xl">
									Clone or download the project from <a
										href="https://github.com/thankyoucode/docker-express-test"
										target="_blank"
										class="font-medium text-[#2496ED] underline"
										>github.com/thankyoucode/docker-express-test</a
									>
									(or via
									<code>git clone https://github.com/thankyoucode/docker-express-test.git</code>).
								</p>

								<div class="grid grid-cols-2 gap-6">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">1. Production Multi-Container Up</h3>
										<p class="">
											Start both the PostgreSQL database and Express app in background mode:
										</p>
										<div class="relative rounded-xl bg-slate-900 p-3 font-mono text-slate-100">
											<button
												class="absolute top-2 right-2 text-slate-400 hover:text-white"
												onclick={() => copyCode('docker compose up --build -d')}>Copy</button
											>
											docker compose up --build -d
										</div>
										<p>
											Access your Todo app at <code>http://localhost:3000</code>.
										</p>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">2. Development Setup (Live Sync)</h3>
										<p class="">Run the dev compose setup with volume mounting &amp; live logs:</p>
										<div class="relative rounded-xl bg-slate-900 p-3 font-mono text-slate-100">
											<button
												class="absolute top-2 right-2 text-slate-400 hover:text-white"
												onclick={() =>
													copyCode('docker compose -f docker-compose-dev.yml up --build -d')}
												>Copy</button
											>
											docker compose -f docker-compose-dev.yml up --build -d
										</div>
										<p>Changes to local files reflect instantly inside the container container!</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm text-slate-500">
								Clean up containers anytime using <code>docker compose down</code>.
							</div>
						</div>

						<!-- SLIDE 23: CONTAINER ORCHESTRATION WHY -->
					{:else if currentSlide === 24}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Orchestration</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									What is Container Orchestration?
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#326CE5] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Container orchestration is a software technology that automates the management,
									deployment, scaling, and networking of containers at scale."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Industry Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-2 gap-8 pt-4">
									<div class="space-y-2">
										<h3 class="font-bold text-slate-800">The Management Challenge</h3>
										<p class="">
											While Docker and Compose are great for single servers, modern cloud
											applications contain thousands of microservices running across hundreds of
											machines, making manual management impossible.
										</p>
									</div>
									<div class="space-y-2">
										<h3 class="font-bold text-slate-800">Automated Tasks</h3>
										<p class="">
											Orchestration engines automatically handle scheduling containers onto nodes,
											load balancing, health monitoring, self-healing, rolling updates, and
											autoscaling.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Eliminates human errors and guarantees application availability.
							</div>
						</div>

						<!-- SLIDE 24: WHAT IS KUBERNETES -->
					{:else if currentSlide === 25}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									What is Kubernetes (K8s)?
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#326CE5] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Kubernetes is an open-source container-orchestration system for automating
									computer application deployment, scaling, and management."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Official CNCF / Kubernetes Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Declarative Model</h3>
										<p class="">
											Define the desired state of your cluster in configuration files (YAML).
											Kubernetes constantly monitors and modifies resources to match this state.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Self-Healing</h3>
										<p class="">
											Restarts failed containers, replaces/reschedules pods when nodes die, and
											destroys containers that don't respond to health checks.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Service Discovery & LB</h3>
										<p class="">
											Exposes containers using DNS names or IPs. If traffic to a container is high,
											K8s can load balance and distribute network traffic automatically.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Originally designed by Google; now maintained by the Cloud Native Computing
								Foundation (CNCF).
							</div>
						</div>

						<!-- SLIDE 25: KUBERNETES CLUSTER ARCHITECTURE OVERVIEW -->
					{:else if currentSlide === 26}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubernetes Cluster Architecture
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-4">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<h3 class="font-bold tracking-wider text-[#326CE5] uppercase">
											Control Plane (Master Node)
										</h3>
										<p class="">
											Manages the cluster's global state. Monitors cluster status, schedules new
											deployments, and handles scaling and health checks:
										</p>
										<ul class="list-inside list-disc space-y-2">
											<li><code>kube-apiserver</code>: Entry gateway for REST commands.</li>
											<li><code>etcd</code>: Distributed key-value store database.</li>
											<li><code>kube-scheduler</code>: Assigns pods to worker nodes.</li>
											<li>
												<code>kube-controller-manager</code>: Runs background controller loops.
											</li>
										</ul>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<h3 class="font-bold tracking-wider text-slate-800 uppercase">Worker Nodes</h3>
										<p class="">
											Machines (physical or virtual) that run the application containers (Pods).
											They take commands from the Control Plane:
										</p>
										<ul class="list-inside list-disc space-y-2">
											<li><code>kubelet</code>: Primary node agent ensuring container health.</li>
											<li><code>kube-proxy</code>: Manages node network routing rules.</li>
											<li>
												<code>Container Runtime</code>: Engine executing containers (e.g.
												containerd).
											</li>
											<li><code>Pods</code>: Running application instances.</li>
										</ul>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Control Plane components communicate securely with Worker Nodes via TLS.
							</div>
						</div>

						<!-- SLIDE 26: INTERACTIVE KUBERNETES ARCHITECTURE CLICK-TO-INSPECT -->
					{:else if currentSlide === 27}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Interactive Architecture Diagram</span
								>
							</div>

							<div class="my-auto grid grid-cols-3 items-stretch gap-6">
								<!-- Control Plane Nodes -->
								<div
									class="border-slate-150 flex flex-col justify-between space-y-4 rounded-2xl border bg-blue-50/10 p-5"
								>
									<div>
										<h3 class="font-bold tracking-wider text-slate-800 uppercase">
											Control Plane (Master)
										</h3>
										<p class="mt-1">Cluster brain and API gateway.</p>
									</div>

									<div class="flex flex-col gap-2">
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'apiserver'
												? 'border-[#326CE5] bg-[#326CE5] text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'apiserver')}
											onfocus={() => (activeK8sComponent = 'apiserver')}
										>
											kube-apiserver
										</button>
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'etcd'
												? 'border-[#326CE5] bg-[#326CE5] text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'etcd')}
											onfocus={() => (activeK8sComponent = 'etcd')}
										>
											etcd database
										</button>
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'scheduler'
												? 'border-[#326CE5] bg-[#326CE5] text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'scheduler')}
											onfocus={() => (activeK8sComponent = 'scheduler')}
										>
											kube-scheduler
										</button>
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'controller'
												? 'border-[#326CE5] bg-[#326CE5] text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'controller')}
											onfocus={() => (activeK8sComponent = 'controller')}
										>
											kube-controller-manager
										</button>
									</div>
								</div>

								<!-- Worker Node -->
								<div
									class="border-slate-150 flex flex-col justify-between space-y-4 rounded-2xl border bg-slate-50/50 p-5"
								>
									<div>
										<h3 class="font-bold tracking-wider text-slate-800 uppercase">Worker Node</h3>
										<p class="mt-1">Executes container workloads.</p>
									</div>

									<div class="flex flex-col gap-2">
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'kubelet'
												? 'border-slate-800 bg-slate-800 text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'kubelet')}
											onfocus={() => (activeK8sComponent = 'kubelet')}
										>
											kubelet agent
										</button>
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'proxy'
												? 'border-slate-800 bg-slate-800 text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'proxy')}
											onfocus={() => (activeK8sComponent = 'proxy')}
										>
											kube-proxy rules
										</button>
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'runtime'
												? 'border-slate-800 bg-slate-800 text-white'
												: 'bg-white text-slate-700 hover:bg-slate-50'}"
											onclick={() => (activeK8sComponent = 'runtime')}
											onfocus={() => (activeK8sComponent = 'runtime')}
										>
											Container Runtime
										</button>
										<button
											class="rounded-lg border p-2.5 text-left font-semibold transition-all {activeK8sComponent ===
											'pod'
												? 'border-emerald-600 bg-emerald-600 text-white'
												: 'bg-emerald-50 text-emerald-800 hover:bg-emerald-100'}"
											onclick={() => (activeK8sComponent = 'pod')}
											onfocus={() => (activeK8sComponent = 'pod')}
										>
											Pods (Workloads)
										</button>
									</div>
								</div>

								<!-- Inspect / Details panel -->
								<div
									class="flex min-h-64 flex-col justify-center rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									{#if activeK8sComponent}
										<div in:fade={{ duration: 120 }}>
											<span class="block text-sm font-bold tracking-wider text-slate-400 uppercase"
												>{k8sComponentInfo[activeK8sComponent].type}</span
											>
											<h4 class="mt-1 text-base font-extrabold text-slate-900">
												{k8sComponentInfo[activeK8sComponent].title}
											</h4>
											<p class="mt-3">
												{k8sComponentInfo[activeK8sComponent].desc}
											</p>
											<p class="mt-3 border-t border-slate-200/60 pt-3 italic">
												<strong>Official Docs:</strong>
												{k8sComponentInfo[activeK8sComponent].officialRef}
											</p>
										</div>
									{:else}
										<div class="text-center text-sm italic">
											Click on any component on the left or middle column to inspect its role and
											official Kubernetes documentation description.
										</div>
									{/if}
								</div>
							</div>

							<div class="mt-2 text-sm">
								Kubectl CLI connects directly to the kube-apiserver port.
							</div>
						</div>

						<!-- SLIDE 27: K8S CORE OBJECT: PODS -->
					{:else if currentSlide === 28}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Objects</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubernetes Objects: Pods
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#326CE5] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Pods are the smallest deployable units of computing that you can create and
									manage in Kubernetes."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Kubernetes Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Containers and Pods</h3>
										<p class="">
											A Pod represents a single instance of a running process. It can host a single
											container, or multiple tightly-coupled containers that need to share
											resources.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Shared Storage & IP</h3>
										<p class="">
											All containers in a Pod share the same network namespace (IP address and
											ports) and can mount the same shared storage volumes.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Ephemeral Lifecycle</h3>
										<p class="">
											Pods are created, run, and eventually destroyed. They are ephemeral and do not
											self-heal on their own. We use Controllers to manage their lifecycle.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Multiple containers in a single Pod communicate locally via localhost interfaces.
							</div>
						</div>

						<!-- SLIDE 28: K8S CORE OBJECT: DEPLOYMENTS -->
					{:else if currentSlide === 29}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Objects</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubernetes Objects: Deployments
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#326CE5] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"A Deployment provides declarative updates for Pods and ReplicaSets."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Kubernetes Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Replicas & Scale</h3>
										<p class="">
											Specify the desired number of Pod instances (replicas). The Deployment
											controller ensures that number of Pods run across worker nodes.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Self-Healing</h3>
										<p class="">
											If a worker node crashes, the Deployment controller automatically recreates
											the lost Pods on other healthy nodes to restore the replica count.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Rolling Updates</h3>
										<p class="">
											Update your app to a new version with zero downtime. The Deployment controller
											replaces old pods with new ones sequentially.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Deployments abstract Pod creation details, providing version rollbacks and scaling
								controls.
							</div>
						</div>

						<!-- SLIDE 29: PRACTICAL K8S DEPLOYMENT YAML -->
					{:else if currentSlide === 30}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Config</span
								>
							</div>

							<div class="my-auto grid grid-cols-5 items-stretch gap-6">
								<!-- Code View -->
								<div
									class="col-span-3 flex flex-col justify-between rounded-2xl bg-slate-900 p-4 text-slate-200"
								>
									<div
										class="mb-1 flex items-center justify-between border-b border-slate-800 pb-1 font-mono text-sm text-slate-400"
									>
										<span>deployment.yaml</span>
										<button
											class="hover:text-white"
											onclick={() =>
												copyCode(
													`apiVersion: apps/v1\nkind: Deployment\nmetadata:\n  name: flask-deployment\n  labels:\n    app: flask-web\nspec:\n  replicas: 3\n  selector:\n    matchLabels:\n      app: flask-web\n  template:\n    metadata:\n      labels:\n        app: flask-web\n    spec:\n      containers:\n      - name: flask\n        image: flask-app:v1\n        ports:\n        - containerPort: 5000`
												)}>Copy</button
										>
									</div>
									<pre class="space-y-0.5 font-mono leading-normal select-text">
apiVersion: apps/v1
<span class="text-blue-400">kind: Deployment</span>
metadata:
  name: flask-deployment
  labels:
    app: flask-web
spec:
  <span class="font-bold text-amber-400">replicas: 3</span>
  selector:
    matchLabels:
      <span class="font-bold text-emerald-400">app: flask-web</span>
  template:
    metadata:
      labels:
        <span class="font-bold text-emerald-400">app: flask-web</span>
    spec:
      containers:
      - name: flask
        image: flask-app:v1
        ports:
        - containerPort: 5000</pre>
								</div>

								<!-- Explanations -->
								<div
									class="col-span-2 flex flex-col justify-center space-y-4 rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									<div class="space-y-1">
										<h4 class="font-bold text-slate-800">Deployment Resource</h4>
										<p class="">
											Declares a Deployment object. API server maps this to controllers which manage
											ReplicaSets automatically.
										</p>
									</div>
									<div class="space-y-1">
										<h4 class="font-bold text-slate-800">Replicas Definition</h4>
										<p class="">
											Requests <code>3</code> running Pod instances. If any instance crashes, K8s will
											spin up a replacement immediately.
										</p>
									</div>
									<div class="space-y-1">
										<h4 class="font-bold text-slate-800">Labels and Selectors</h4>
										<p class="">
											Selects pods matching <code>app: flask-web</code>. Connects the deployment
											controller to its child pods.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Apply this config to your cluster using 'kubectl apply -f deployment.yaml'.
							</div>
						</div>

						<!-- SLIDE 30: K8S CORE OBJECT: SERVICES -->
					{:else if currentSlide === 31}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Objects</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubernetes Objects: Services
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#326CE5] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"An abstract way to expose an application running on a set of Pods as a network
									service."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Kubernetes Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">ClusterIP (Default)</h3>
										<p class="">
											Exposes the service on a cluster-internal IP. Good for backend apps or
											database services that should only be accessible inside the cluster.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">NodePort</h3>
										<p class="">
											Exposes the service on each Node's IP at a static port (30000-32767). Allows
											routing external traffic to the service from outside the cluster.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">LoadBalancer</h3>
										<p class="">
											Exposes the service externally using a cloud provider's load balancer (e.g.
											AWS ELB). Automatically handles external IP allocation and routing.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Services use label selectors to discover and direct traffic to Pod instances
								automatically.
							</div>
						</div>

						<!-- SLIDE 31: PRACTICAL K8S SERVICE YAML -->
					{:else if currentSlide === 32}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Config</span
								>
							</div>

							<div class="my-auto grid grid-cols-5 items-stretch gap-6">
								<!-- Code View -->
								<div
									class="col-span-3 flex flex-col justify-between rounded-2xl bg-slate-900 p-5 text-slate-200"
								>
									<div
										class="mb-2 flex items-center justify-between border-b border-slate-800 pb-2 font-mono text-sm text-slate-400"
									>
										<span>service.yaml</span>
										<button
											class="hover:text-white"
											onclick={() =>
												copyCode(
													`apiVersion: v1\nkind: Service\nmetadata:\n  name: flask-service\nspec:\n  selector:\n    app: flask-web\n  ports:\n    - protocol: TCP\n      port: 80\n      targetPort: 5000\n  type: NodePort`
												)}>Copy</button
										>
									</div>
									<pre class="space-y-0.5 font-mono leading-normal select-text">
apiVersion: v1
<span class="text-blue-400">kind: Service</span>
metadata:
  name: flask-service
spec:
  selector:
    <span class="font-bold text-emerald-400">app: flask-web</span>
  ports:
    - protocol: TCP
      <span class="font-bold text-amber-400">port: 80</span>
      <span class="font-bold text-purple-400">targetPort: 5000</span>
  <span class="font-bold text-cyan-400">type: NodePort</span>
									</pre>
								</div>

								<!-- Explanations -->
								<div
									class="col-span-2 flex flex-col justify-center space-y-4 rounded-2xl border border-slate-100 bg-slate-50 p-5"
								>
									<div class="space-y-1">
										<h4 class="font-bold text-slate-800">Service Definition</h4>
										<p class="">
											Exposes the application on a network interface. Selects target Pods using the <code
												>app: flask-web</code
											> label.
										</p>
									</div>
									<div class="space-y-1">
										<h4 class="font-bold text-slate-800">Port Configuration</h4>
										<p class="">
											Exposes port <code>80</code> inside the cluster and maps it to the target port
											<code>5000</code> of the running flask app container.
										</p>
									</div>
									<div class="space-y-1">
										<h4 class="font-bold text-slate-800">NodePort Exposure</h4>
										<p class="">
											Exposes a random port (30000-32767) on all cluster nodes. External traffic
											sending requests to that port is routed to the pods.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Apply this config to expose your app using 'kubectl apply -f service.yaml'.
							</div>
						</div>

						<!-- SLIDE 32: K8S CORE OBJECT: CONFIGMAPS & SECRETS -->
					{:else if currentSlide === 33}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Objects</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubernetes ConfigMaps & Secrets
								</h2>

								<p class="max-w-3xl text-lg font-light text-slate-700">
									Decouple configuration parameters from container images. Keep configuration
									variables separate from your application code.
								</p>

								<div class="grid grid-cols-2 gap-8 pt-4">
									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<h3 class="font-bold text-slate-800">ConfigMaps</h3>
										<p class="font-light">
											Used to store non-confidential configuration data in key-value pairs. Can be
											injected into container runtimes as environment variables, command-line
											arguments, or mounted configuration files.
										</p>
										<div class="rounded-xl bg-slate-900 p-2 font-mono text-slate-300">
											kubectl create configmap app-config --from-literal=API_URL="api.domain.com"
										</div>
									</div>

									<div class="space-y-3 rounded-2xl border border-slate-100 bg-slate-50 p-6">
										<h3 class="font-bold text-slate-800">Secrets</h3>
										<p class="font-light">
											Used to store sensitive data like passwords, OAuth tokens, and SSH keys.
											Secrets are stored in base64 format and injected into Pods without exposing
											raw text in configs.
										</p>
										<div class="rounded-xl bg-slate-900 p-2 font-mono text-slate-300">
											kubectl create secret generic db-pass --from-literal=password="db_secret_pass"
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Both ConfigMaps and Secrets can be dynamically updated without rebuilding container
								images.
							</div>
						</div>

						<!-- SLIDE 33: HELM PACKAGING -->
					{:else if currentSlide === 34}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Tools</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Helm: The Kubernetes Package Manager
								</h2>

								<blockquote
									class="rounded-r-lg border-l-4 border-[#326CE5] bg-slate-50 py-2 pr-4 pl-6 text-xl font-medium text-slate-700 italic"
								>
									"Helm is the package manager for Kubernetes. Helm helps you manage Kubernetes
									applications through Helm Charts."
									<span class="mt-2 block text-right text-sm font-bold text-slate-400"
										>— Helm Official Definition</span
									>
								</blockquote>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Helm Charts</h3>
										<p class="">
											A collection of resource templates and configuration schemas defining a
											Kubernetes application. Simplifies sharing and packaging.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">YAML Templating</h3>
										<p class="">
											Enables dynamic variable injection (e.g. replica count, image tags) using Go
											templating, removing the need for duplicate YAML files across environments.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Release Management</h3>
										<p class="">
											Installs and upgrades application packages cleanly. Supports rolling back to
											previous versions in case of deployment failures.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Common Helm commands: 'helm install', 'helm upgrade', 'helm rollback'.
							</div>
						</div>

						<!-- SLIDE 34: PRACTICAL KUBERNETES SIMULATION MINIKUBE -->
					{:else if currentSlide === 35}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes Simulation</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubernetes Local Simulation: Minikube
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-2">
									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">What is Minikube?</h3>
											<p class="">
												An official Kubernetes tool that runs a local single-node cluster inside a
												VM or Docker container on your computer. Great for local development and
												testing.
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">1. Starting Minikube</h3>
											<p class="">Launch Minikube using Docker as the driver runtime:</p>
											<div
												class="relative mt-2 rounded-lg bg-slate-900 p-3 font-mono text-slate-100"
											>
												<button
													class="absolute top-2 right-2 text-sm text-slate-400 hover:text-white"
													onclick={() => copyCode('minikube start --driver=docker')}>Copy</button
												>
												minikube start --driver=docker
											</div>
										</div>
									</div>

									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">2. Viewing Cluster Dashboard</h3>
											<p class="">
												Open a web-based GUI dashboard to view cluster resources (deployments, pods,
												services, replica sets):
											</p>
											<div
												class="relative mt-2 rounded-lg bg-slate-900 p-3 font-mono text-slate-100"
											>
												<button
													class="absolute top-2 right-2 text-sm text-slate-400 hover:text-white"
													onclick={() => copyCode('minikube dashboard')}>Copy</button
												>
												minikube dashboard
											</div>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">3. Accessing NodePort Services</h3>
											<p class="">
												Creates a tunnel routing localhost requests directly to exposed cluster
												services:
											</p>
											<div
												class="relative mt-2 rounded-lg bg-slate-900 p-3 font-mono text-slate-100"
											>
												<button
													class="absolute top-2 right-2 text-sm text-slate-400 hover:text-white"
													onclick={() => copyCode('minikube service flask-service')}>Copy</button
												>
												minikube service flask-service
											</div>
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Minikube supports basic developer features like ingress, dns, and dashboard plugins.
							</div>
						</div>

						<!-- SLIDE 35: PRACTICAL KUBECTL COMMANDS -->
					{:else if currentSlide === 36}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#326CE5]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Kubernetes CLI</span
								>
							</div>

							<div class="my-auto space-y-4">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Kubectl CLI Commands
								</h2>

								<div class="grid grid-cols-2 gap-4 pt-2">
									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600"
												>kubectl apply -f config.yaml</span
											>
											<span class="font-mono text-sm text-slate-400">Create & Update</span>
										</div>
										<p class="">
											Applies configuration files to the cluster. Creates new resources or updates
											existing ones to match target specifications.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">kubectl get resources</span>
											<span class="font-mono text-sm text-slate-400">List status</span>
										</div>
										<p class="">
											Lists active resources. e.g. <code>kubectl get pods</code> or
											<code>kubectl get deployments</code>. Add the <code>-o wide</code> flag to display
											IP allocations.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600"
												>kubectl describe pod pod-name</span
											>
											<span class="font-mono text-sm text-slate-400">Diagnostics</span>
										</div>
										<p class="">
											Shows details and lifecycle events (e.g. ImagePullBackOff, CrashLoopBackOff)
											of a resource. Useful for debugging configuration errors.
										</p>
									</div>

									<div class="space-y-2 rounded-xl border border-slate-100 bg-slate-50 p-4">
										<div class="flex items-center justify-between">
											<span class="font-mono font-bold text-blue-600">kubectl logs & exec</span>
											<span class="font-mono text-sm text-slate-400">Inspecting</span>
										</div>
										<p class="">
											<code>kubectl logs pod-name</code> fetches STDOUT logs.
											<code>kubectl exec -it pod-name -- bash</code> spawns an interactive shell inside
											a running pod container.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Kubectl relies on kubeconfig credentials (typically stored in ~/.kube/config).
							</div>
						</div>

						<!-- SLIDE 36: CI/CD PIPELINE INTEGRATION -->
					{:else if currentSlide === 37}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>CI/CD DevOps</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Containers in CI/CD Build Pipelines
								</h2>

								<div
									class="border-slate-150 relative space-y-4 rounded-2xl border bg-white p-6 shadow-sm"
								>
									<div class="relative flex items-stretch justify-between gap-2 text-center">
										<!-- Background connecting line -->
										<div class="absolute top-10 right-10 left-10 z-0 h-0.5 bg-slate-200"></div>

										<div
											class="relative z-10 flex-1 rounded-xl border border-slate-200 bg-white p-4 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md"
										>
											<div class="mb-3 flex items-center justify-center">
												<div
													class="flex h-12 w-12 items-center justify-center rounded-full bg-[#FF9900]/10 text-[#FF9900] ring-4 ring-white"
												>
													<svg
														xmlns="http://www.w3.org/2000/svg"
														width="20"
														height="20"
														viewBox="0 0 24 24"
														fill="none"
														stroke="currentColor"
														stroke-width="2"
														stroke-linecap="round"
														stroke-linejoin="round"
														><path d="M12 2L2 7l10 5 10-5-10-5z" /><path d="M2 17l10 5 10-5" /><path
															d="M2 12l10 5 10-5"
														/></svg
													>
												</div>
											</div>
											<div class="mb-2 font-bold text-slate-800">1. Build Image</div>
											<p class="">
												Code commits trigger <code class="text-[#FF9900]">docker build</code>.
												Source code is packaged into read-only layers.
											</p>
										</div>

										<div
											class="z-10 flex items-center justify-center rounded-full bg-white px-1 text-sm text-slate-400"
										>
											<svg
												xmlns="http://www.w3.org/2000/svg"
												width="24"
												height="24"
												viewBox="0 0 24 24"
												fill="none"
												stroke="currentColor"
												stroke-width="2"
												stroke-linecap="round"
												stroke-linejoin="round"
												><line x1="5" y1="12" x2="19" y2="12"></line><polyline
													points="12 5 19 12 12 19"
												></polyline></svg
											>
										</div>

										<div
											class="relative z-10 flex-1 rounded-xl border border-slate-200 bg-white p-4 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md"
										>
											<div class="mb-3 flex items-center justify-center">
												<div
													class="flex h-12 w-12 items-center justify-center rounded-full bg-blue-50 text-blue-600 ring-4 ring-white"
												>
													<svg
														xmlns="http://www.w3.org/2000/svg"
														width="20"
														height="20"
														viewBox="0 0 24 24"
														fill="none"
														stroke="currentColor"
														stroke-width="2"
														stroke-linecap="round"
														stroke-linejoin="round"
														><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"
														></path><polyline points="14 2 14 8 20 8"></polyline><line
															x1="16"
															y1="13"
															x2="8"
															y2="13"
														></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline
															points="10 9 9 9 8 9"
														></polyline></svg
													>
												</div>
											</div>
											<div class="mb-2 font-bold text-slate-800">2. Scan & Test</div>
											<p class="">
												Run unit tests inside the container. Scan image layers for CVE
												vulnerabilities.
											</p>
										</div>

										<div
											class="z-10 flex items-center justify-center rounded-full bg-white px-1 text-sm text-slate-400"
										>
											<svg
												xmlns="http://www.w3.org/2000/svg"
												width="24"
												height="24"
												viewBox="0 0 24 24"
												fill="none"
												stroke="currentColor"
												stroke-width="2"
												stroke-linecap="round"
												stroke-linejoin="round"
												><line x1="5" y1="12" x2="19" y2="12"></line><polyline
													points="12 5 19 12 12 19"
												></polyline></svg
											>
										</div>

										<div
											class="relative z-10 flex-1 rounded-xl border border-slate-200 bg-white p-4 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md"
										>
											<div class="mb-3 flex items-center justify-center">
												<div
													class="flex h-12 w-12 items-center justify-center rounded-full bg-purple-50 text-purple-600 ring-4 ring-white"
												>
													<svg
														xmlns="http://www.w3.org/2000/svg"
														width="20"
														height="20"
														viewBox="0 0 24 24"
														fill="none"
														stroke="currentColor"
														stroke-width="2"
														stroke-linecap="round"
														stroke-linejoin="round"
														><ellipse cx="12" cy="5" rx="9" ry="3"></ellipse><path
															d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"
														></path><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"></path></svg
													>
												</div>
											</div>
											<div class="mb-2 font-bold text-slate-800">3. Registry Push</div>
											<p class="">
												Tag image with Git SHA and <code class="text-purple-600">docker push</code> to
												secure registry (ECR/Hub).
											</p>
										</div>

										<div
											class="z-10 flex items-center justify-center rounded-full bg-white px-1 text-sm text-slate-400"
										>
											<svg
												xmlns="http://www.w3.org/2000/svg"
												width="24"
												height="24"
												viewBox="0 0 24 24"
												fill="none"
												stroke="currentColor"
												stroke-width="2"
												stroke-linecap="round"
												stroke-linejoin="round"
												><line x1="5" y1="12" x2="19" y2="12"></line><polyline
													points="12 5 19 12 12 19"
												></polyline></svg
											>
										</div>

										<div
											class="relative z-10 flex-1 rounded-xl border border-slate-200 bg-white p-4 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md"
										>
											<div class="mb-3 flex items-center justify-center">
												<div
													class="flex h-12 w-12 items-center justify-center rounded-full bg-emerald-50 text-emerald-600 ring-4 ring-white"
												>
													<svg
														xmlns="http://www.w3.org/2000/svg"
														width="20"
														height="20"
														viewBox="0 0 24 24"
														fill="none"
														stroke="currentColor"
														stroke-width="2"
														stroke-linecap="round"
														stroke-linejoin="round"
														><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"
														></polygon></svg
													>
												</div>
											</div>
											<div class="mb-2 font-bold text-slate-800">4. K8s Deploy</div>
											<p class="">
												Update cluster deployment with the new verified tag for automated rollout.
											</p>
										</div>
									</div>

									<div class="space-y-2 border-t border-slate-100 pt-4">
										<h4 class="font-bold text-slate-800">Pipeline Advantage</h4>
										<p class="font-light">
											Docker eliminates "it works on my machine" bugs. The exact container image
											verified in the testing pipeline runs in production without configuration
											changes.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Common registries: Docker Hub, AWS ECR, GitHub Container Registry (GHCR).
							</div>
						</div>

						<!-- SLIDE 37: SECURITY & MONITORING BEST PRACTICES -->
					{:else if currentSlide === 38}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Operations</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Security & Operational Best Practices
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-2">
									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">1. Minimize Attack Surface</h3>
											<p class="font-light">
												Use small, secure base images (e.g. <code>alpine</code> or
												<code>distroless</code>). Exclude dev utilities like package managers,
												compiler tools, or debuggers from production images.
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">2. Run as Non-Root User</h3>
											<p class="font-light">
												By default, containers run processes as root. Change user privileges inside
												the Dockerfile (<code>USER appuser</code>) to limit damage if a container is
												compromised.
											</p>
										</div>
									</div>

									<div class="space-y-4">
										<div>
											<h3 class="mb-1 font-bold text-slate-800">3. Set Resource Limits</h3>
											<p class="font-light">
												Always define CPU and memory limits in container configs. Prevents single
												containers from consuming all host resources and crashing adjacent services.
											</p>
										</div>
										<div>
											<h3 class="mb-1 font-bold text-slate-800">4. Immutable File System</h3>
											<p class="font-light">
												Mount root filesystem as read-only (<code>--read-only</code>) where
												possible. Restricts attackers from downloading and executing malicious
												scripts inside running containers.
											</p>
										</div>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Regularly run image scanning tools (like Trivy or Docker Scout) in build pipelines.
							</div>
						</div>

						<!-- SLIDE 38: MONITORING & OBSERVABILITY -->
					{:else if currentSlide === 39}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-[#FF9900]"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>Operations</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Container Monitoring & Observability
								</h2>

								<div class="grid grid-cols-3 gap-6 pt-4">
									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Resource Metrics</h3>
										<p class="">
											Track CPU, memory usage, network traffic, and disk I/O. Use tools like
											Prometheus to collect node-level metrics and Grafana to visualize data.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Health Probes</h3>
										<p class="">
											Configure Liveness probes to detect if a container needs restarting, and
											Readiness probes to check if it is ready to receive network traffic.
										</p>
									</div>

									<div class="space-y-2 rounded-2xl border border-slate-100 bg-slate-50 p-5">
										<h3 class="font-bold text-slate-800">Centralized Logging</h3>
										<p class="">
											Ship container logs (STDOUT/STDERR) to a centralized storage hub (like
											Elasticsearch, Fluentd, Grafana Loki, or AWS CloudWatch) for searching and
											debugging.
										</p>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Observability is essential to maintain service level agreements (SLAs) in
								production.
							</div>
						</div>

						<!-- SLIDE 39: OFFICIAL DOCUMENTATION LINKS -->
					{:else if currentSlide === 40}
						<div class="flex h-full flex-col justify-between">
							<div class="flex items-center gap-3">
								<div class="h-6 w-2.5 rounded-full bg-slate-800"></div>
								<span class="text-sm font-bold tracking-wider text-slate-400 uppercase"
									>References</span
								>
							</div>

							<div class="my-auto space-y-6">
								<h2 class="text-4xl font-bold tracking-tight text-slate-900">
									Official Documentation Links
								</h2>

								<div class="grid grid-cols-2 gap-8 pt-2">
									<div class="space-y-3">
										<h3 class="border-b border-slate-100 pb-2 font-bold text-slate-800">
											Docker Platform Docs
										</h3>
										<ul class="space-y-2">
											<li>
												<a
													href="https://docs.docker.com/"
													target="_blank"
													class="font-mono text-blue-600 hover:underline">docs.docker.com</a
												>
												<span class="text-sm text-slate-400">— Core Docker documentation</span>
											</li>
											<li>
												<a
													href="https://docs.docker.com/engine/reference/commandline/cli/"
													target="_blank"
													class="font-mono text-blue-600 hover:underline"
													>docs.docker.com/engine/reference/cli</a
												>
												<span class="text-sm text-slate-400">— CLI commands breakdown</span>
											</li>
											<li>
												<a
													href="https://docs.docker.com/compose/"
													target="_blank"
													class="font-mono text-blue-600 hover:underline">docs.docker.com/compose</a
												>
												<span class="text-sm text-slate-400">— Docker Compose reference</span>
											</li>
										</ul>
									</div>

									<div class="space-y-3">
										<h3 class="border-b border-slate-100 pb-2 font-bold text-slate-800">
											Kubernetes & Cloud Docs
										</h3>
										<ul class="space-y-2">
											<li>
												<a
													href="https://kubernetes.io/docs/"
													target="_blank"
													class="font-mono text-blue-600 hover:underline">kubernetes.io/docs</a
												>
												<span class="text-sm text-slate-400">— Official Kubernetes guides</span>
											</li>
											<li>
												<a
													href="https://aws.amazon.com/what-is/containerization/"
													target="_blank"
													class="font-mono text-blue-600 hover:underline"
													>aws.amazon.com/what-is/containerization</a
												>
												<span class="text-sm text-slate-400">— AWS Containerization overview</span>
											</li>
											<li>
												<a
													href="https://helm.sh/docs/"
													target="_blank"
													class="font-mono text-blue-600 hover:underline">helm.sh/docs</a
												>
												<span class="text-sm text-slate-400"
													>— Helm Package Manager documentation</span
												>
											</li>
										</ul>
									</div>
								</div>
							</div>
							<div class="mt-2 text-sm">
								Ensure your local cluster runs the version matching production docs.
							</div>
						</div>
					{/if}
				</div>
			</div>
		{/key}
	</div>

	<!-- ABSOLUTE ZOOM BUTTONS IN THE CORNER -->
	<div
		class="absolute top-6 right-6 z-50 flex items-center gap-1.5 opacity-40 transition-opacity hover:opacity-100"
	>
		<button
			class="flex h-7 w-7 cursor-pointer items-center justify-center rounded-full border border-slate-200 bg-white/50 shadow-sm backdrop-blur transition-all select-none hover:bg-slate-50 hover:text-slate-800"
			title="Zoom Out (Arrow Down)"
			onclick={zoomOut}
		>
			<!-- Minus Icon SVG -->
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="14"
				height="14"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2.5"
				stroke-linecap="round"
				stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line></svg
			>
		</button>
		<div class="w-8 text-center font-mono text-[10px] font-medium">
			{Math.round(zoom * 100)}%
		</div>
		<button
			class="flex h-7 w-7 cursor-pointer items-center justify-center rounded-full border border-slate-200 bg-white/50 shadow-sm backdrop-blur transition-all select-none hover:bg-slate-50 hover:text-slate-800"
			title="Zoom In (Arrow Up)"
			onclick={zoomIn}
		>
			<!-- Plus Icon SVG -->
			<svg
				xmlns="http://www.w3.org/2000/svg"
				width="14"
				height="14"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2.5"
				stroke-linecap="round"
				stroke-linejoin="round"
				><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"
				></line></svg
			>
		</button>
	</div>

	<!-- TOAST NOTIFICATION FOR COPIED TEXT -->
	{#if copiedText}
		<div
			transition:fade={{ duration: 150 }}
			class="absolute bottom-6 left-6 z-50 flex items-center gap-2 rounded-xl border border-slate-800 bg-slate-900 px-4 py-2.5 font-mono text-emerald-400 shadow-lg"
		>
			<svg class="h-3.5 w-3.5 fill-current" viewBox="0 0 20 20"
				><path d="M0 11l2-2 5 5L18 3l2 2L7 18z" /></svg
			>
			{copiedText}
		</div>
	{/if}

	<!-- CLICKABLE SIDES FOR SMART BOARD / TOUCH SCREEN NAVIGATION (INVISIBLE CHEVRON TRIGGERS) -->
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		class="group absolute top-0 left-0 z-40 flex h-full w-[6%] cursor-pointer items-center justify-start"
		onclick={prevSlide}
	>
		<div
			class="pl-4 text-3xl font-light text-slate-400 opacity-0 transition-opacity select-none group-hover:opacity-40"
		>
			‹
		</div>
	</div>

	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		class="group absolute top-0 right-0 z-40 flex h-full w-[6%] cursor-pointer items-center justify-end"
		onclick={nextSlide}
	>
		<div
			class="pr-4 text-3xl font-light text-slate-400 opacity-0 transition-opacity select-none group-hover:opacity-40"
		>
			›
		</div>
	</div>
</main>

<style>
	:global(html, body) {
		margin: 0;
		padding: 0;
		width: 100vw;
		height: 100vh;
		overflow: hidden;
		background-color: #f3f5f9;
		transition: font-size 0.15s ease-out;
	}

	:global(h1, h2, h3, h4) {
		font-family: 'Outfit', sans-serif;
	}

	:global(code, pre) {
		font-family: 'JetBrains Mono', monospace;
	}
</style>
