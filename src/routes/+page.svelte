<script lang="ts">
	// import welcome from '$lib/images/svelte-welcome.webp';
	import me from '$lib/images/me-line.jpg';
	import Separator from '$lib/components/ui/separator/separator.svelte';
	import {
		Github,
		Youtube,
		MapPinned,
		Phone,
		Mail,
		Send,
		Facebook,
		Instagram,
		Linkedin,
		ArrowDown
	} from 'lucide-svelte';
	import { writable } from 'svelte/store';
	import { onMount } from 'svelte';

	const skills = [
		{
			title: 'Skills',
			data: [
				{
					name: 'Web Development',
					src: 'https://img.shields.io/badge/Web%20Development-000000?style=for-the-badge&logo=webflow&logoColor=white'
				},
				{
					name: 'Cybersecurity',
					src: 'https://img.shields.io/badge/Cybersecurity-000000?style=for-the-badge&logo=cybersecurity&logoColor=white'
				}
			]
		},
		{
			title: 'Interests',
			data: [
				{
					name: 'Videography & photography',
					src: 'https://img.shields.io/badge/Videography%20&%20Photography-000000?style=for-the-badge&logo=videography&logoColor=white'
				},
				{
					name: 'Driving Enthusiast',
					src: 'https://img.shields.io/badge/Driving%20Enthusiast-000000?style=for-the-badge&logo=driving&logoColor=white'
				},
				{
					name: 'Traveling',
					src: 'https://img.shields.io/badge/Traveling-000000?style=for-the-badge&logo=traveling&logoColor=white'
				}
			]
		}
	];

	const Experiences = [
		{
			title: 'Tech & Robot',
			data: [
				{
					name: '2014 - 2018 Power Tech International Robot Contest - Bronze Medal🥉 - Gold Medal🥇',
					description: ''
				},
				{
					name: '2019 TIRT All-Robot International Invitational Tournament - Bronze Medal🥉',
					description: ''
				},
				{
					name: '2020 National Skills Competition robotics Central Division - Gold Medal🥇',
					description: ''
				},
				{
					name: '2020 National Skills Competition robotics - 6th Place',
					description: ''
				},
				{
					name: '2021 National Skills Competition robotics Central Division - Silver Medal🥈',
					description: ''
				},
				{
					name: '2021 National Skills Competition robotics - Gold Medal🥇',
					description: ''
				}
			]
		},
		{
			title: 'Invention',
			data: [
				{ name: 'Taiwan Innovation Expo - Distinguished Inventor Pavilion', description: '' },
				{
					name: '2016 Concours Lépine International Paris - Gold Medal🥇',
					description: ''
				},
				{
					name: 'Competition at the International Exhibition of Inventions in Paris, France and Special Prize in Poland - Gold Medal🥇',
					description: ''
				},
				{
					name: 'Competition at the International Invention Exhibition in Brussels, Belgium - Bronze Medal🥉',
					description: ''
				},
				{
					name: 'The 5th Suzhou-Taiwan Youth Creativity and Innovation Competition 2019 - Silver Medal🥈',
					description: ''
				},
				{
					name: 'Ministry of Education National Higher Secondary School Professional Cluster - 110 Years Project and Creative Production Competition - Masterpiece',
					description: ''
				}
			]
		},
		{
			title: 'Verification',
			data: [
				{
					name: 'Miaoli County Gifted and Talented Program for the 105th School Year and Gifted and Talented in the Arts Assessment',
					description: ''
				},
				{
					name: "Miaoli County's 103～105 First Half Year Out-of-School Expert and Teacher Model Support Program for Gifted Education-Creative Invention Field",
					description: ''
				},
				{
					name: 'Prague Music Certification - 9 Grades',
					description: ''
				}
			]
		},
		{
			title: 'Work',
			data: [
				{
					name: 'REMISYS',
					description:
						'Robotics Instructor, Robotics Research Engineer, Robotics Maintenance Engineer'
				},
				{
					name: 'Bidbuy4u',
					description: 'EV3 LEGO Robotics Instructor'
				},
				{
					name: 'Photon Future 光速未來有限公司',
					description: 'Front-end Engineer'
				}
			]
		},
		{
			title: 'Now',
			data: [
				{ name: 'Studying in NTUST', description: '' },
				{ name: 'Work in Oring 威力工業網絡有限公司', description: '' }
			]
		}
	];

	const visible = writable(true);

	onMount(() => {
		const targetHomePage = document.getElementById('homepage');
		if (!targetHomePage) return;

		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					visible.set(entry.isIntersecting);
				});
			},
			{ threshold: 0.85 }
		);

		observer.observe(targetHomePage);

		return () => {
			observer.disconnect();
		};
	});
</script>

<svelte:head>
	<title>About Me</title>
	<meta name="description" content="Allen's website" />
</svelte:head>

<section id="homepage">
	<div
		class="flex flex-row flex-wrap justify-start items-center pb-24 m-0 h-screen sm:p-0 sm:flex-nowrap"
	>
		<aside class="flex w-1/2 h-auto sm:1/2">
			<picture class="w-full h-auto sm:w-[60%]">
				<img src={me} alt="me" />
			</picture>
		</aside>
		<article class="w-full sm:w-2/3">
			<h1 class="text-[32px] font-bold sm:text-xl">Hey, this is Allen</h1>
			I'm a college student and I love adventure, computer science, music, and photography.
		</article>
	</div>
	{#if $visible}
		<i class="scroll-icon">
			<ArrowDown />
		</i>
	{/if}
</section>

<section id="experiences">
	<h1 class="mb-5 text-[40px]">Skills & Interests</h1>
	<article>
		<section class="flex flex-col gap-4">
			{#each skills as { title, data } (title)}
				<h1 class="text-xl">
					{title}
					<article class="flex flex-row gap-2 flex-wrap">
						{#each data as { name, src } (name)}
							<img alt={name} {src} />
						{/each}
					</article>
				</h1>
			{/each}
		</section>
	</article>
</section>

<section>
	<h1 class="mb-5 text-[40px]">Experiences</h1>
	<article>
		<section>
			<div
				class="grid grid-row-[max-content_1px_1fr] gap-5 items-start sm:grid-cols-[max-content_1px_1fr] sm:gap-10"
			>
				{#each Experiences as { title, data } (title)}
					<h1 class="text-2xl font-bold">{title}</h1>
					<Separator class="h-full sm:block hidden sm:orientation-horizontal" />
					<article class="flex flex-col gap-5">
						{#each data as { name, description } (name)}
							<div class="flex flex-col gap-2">
								<h2>{name}</h2>
								{#if description}
									<p>{description}</p>
								{/if}
							</div>
						{/each}
					</article>
				{/each}
			</div>
		</section>
	</article>
</section>

<section>
	<h1 class="mb-5 text-[40px]">Contact Me</h1>
	<article>
		<section class="flex flex-col gap-4">
			<a
				class="flex flex-row items-center gap-2"
				href="https://maps.app.goo.gl/yRhGqYAGgVU8oYXJ7?g_st=com.google.maps.preview.copy"
			>
				<MapPinned strokeWidth={1} class="h-10 w-10" />
				Taiwan (R.O.C.)
			</a>
			<a class="flex flex-row items-center gap-2" href="tel:+886978247835">
				<Phone strokeWidth={1} class="h-10 w-10" />
				Phone: +886 978247835
			</a>
			<a class="flex flex-row items-center gap-2" href="mailto:allen0523win@gmail.com">
				<Mail strokeWidth={1} class="h-10 w-10" />
				Email: allen0523win@gmail.com
			</a>
			<a class="flex flex-row items-center gap-2" href="https://t.me/AllenTing">
				<Send strokeWidth={1} class="h-10 w-10" />
				@AllenTing
			</a>
		</section>
	</article>
</section>

<section>
	<h1 class="mb-5 text-[40px]">Social Media</h1>
	<article>
		<section class="flex flex-col gap-4">
			<a class="flex flex-row items-center gap-2" href="https://github.com/Ting-Tech">
				<Github strokeWidth={1} class="h-10 w-10" />
				Ting-Tech
			</a>
			<a class="flex flex-row items-center gap-2" href="https://www.youtube.com/@allenting-23">
				<Youtube strokeWidth={1} class="h-10 w-10" />
				AllenTing
			</a>
			<a
				class="flex flex-row items-center gap-2"
				href="https://www.facebook.com/share/16RutnVqY5/?mibextid=wwXIfr"
			>
				<Facebook strokeWidth={1} class="h-10 w-10" />
				Allen Ting
			</a>
			<a
				class="flex flex-row items-center gap-2"
				href="https://www.instagram.com/allen_ting.0523?igsh=MTB3YnJqcjVtZzFybg%3D%3D&utm_source=qr"
			>
				<Instagram strokeWidth={1} class="h-10 w-10" />
				allen_ting.0523
			</a>
			<a class="flex flex-row items-center gap-2" href="https://www.linkedin.com/in/allen523">
				<Linkedin strokeWidth={1} class="h-10 w-10" />
				鄭健廷(Allen)
			</a>
		</section>
	</article>
</section>

<style>
	.scroll-icon {
		position: fixed;
		bottom: 40px;
		left: 50%;
		transform: translateX(-50%);
		font-size: 2rem;
		cursor: pointer;
		animation: bounce 1.5s infinite;
		color: #999;
	}

	@keyframes bounce {
		0%,
		100% {
			transform: translateX(-50%) translateY(0);
		}
		50% {
			transform: translateX(-50%) translateY(10px);
		}
	}
</style>
