---
title: "How to Block Ads and Trackers Using Control D DNS on Windows 11"
date: "2026-12-09T20:56:00+02:00"
draft: false
slug: "how-to-block-ads-trackers-using-control-d"
url: "/2026/12/how-to-block-ads-trackers-using-control-d/"
description: "Learn how to configure Control D Free DNS on Windows 11, Microsoft Edge and Android to help block unwanted ads, trackers and malicious domains."
tags:
  - "Control D"
  - "DNS"
  - "Windows 11"
  - "Microsoft Edge"
  - "Online Security"
  - "Privacy"
  - "Technology"
  - "South Africa"
cover:
  image: "/images/blog/control-d-dns-windows-11.png"
  alt: "KAPYA MARKET guide to blocking ads and trackers using Control D DNS on Windows 11"
  hiddenInSingle: false
---

<p>Are you tired of unwanted advertisements, tracking domains and suspicious websites while browsing the internet? There is a simple DNS-based solution worth exploring: <strong>Control D Free DNS</strong>.</p>

<p>In this tutorial, I will show you how I configured Control D on my Windows 11 computer, Microsoft Edge browser and Android phone. You can follow the same steps to improve your browsing privacy and help block access to many known advertising, tracking and malicious domains.</p>

<h2>What Is Control D DNS?</h2>

<p>Control D is a DNS service that can filter internet requests before your device connects to a website or online service. Depending on the resolver and filtering settings you use, it can help block advertising, tracking and known malicious domains.</p>

<p>DNS filtering is not a complete advertisement blocker, antivirus programme or replacement for safe browsing habits. Some adverts may still appear, especially when they are delivered from the same domains as website content.</p>

<h2>What You Need Before Starting</h2>

<ul>
<li>A Windows 11 computer.</li>
<li>An internet connection.</li>
<li>Access to your network settings.</li>
<li>Microsoft Edge, if you want to configure browser-level DNS separately.</li>
<li>Control D Free DNS settings shown in this tutorial.</li>
</ul>

<h2>Step 1: Configure Control D on Windows 11</h2>

<p>First, open your Windows 11 settings.</p>

<ol>
<li>Press <strong>Windows + I</strong> on your keyboard.</li>
<li>Select <strong>Network &amp; internet</strong>.</li>
<li>Choose Wi-Fi if you are connected wirelessly.</li>
<li>Open your connected Wi-Fi network properties.</li>
<li>Find DNS server assignment and click <strong>Edit</strong>.</li>
<li>Change the setting to <strong>Manual</strong>.</li>
<li>Enable IPv4.</li>
</ol>

<p>Enter the following Control D DNS addresses:</p>

<table>
<thead>
<tr><th>Setting</th><th>Value</th></tr>
</thead>
<tbody>
<tr><td>Preferred DNS</td><td>76.76.2.2</td></tr>
<tr><td>Alternate DNS</td><td>76.76.10.2</td></tr>
</tbody>
</table>

<p>For DNS over HTTPS, select the manual template option if available and enter:</p>

<pre><code>https://freedns.controld.com/p2</code></pre>

<p>Save your changes. Windows should now use the configured DNS resolver for that network. If you use Ethernet instead of Wi-Fi, configure the Ethernet connection's DNS settings.</p>

<h2>Step 2: Configure Control D in Microsoft Edge</h2>

<p>Microsoft Edge has its own Secure DNS setting. You can configure it separately so that the browser uses the Control D DNS-over-HTTPS endpoint.</p>

<ol>
<li>Open Microsoft Edge.</li>
<li>Click the three-dot menu in the top-right corner.</li>
<li>Select Settings.</li>
<li>Open Privacy, search, and services.</li>
<li>Find the Security section.</li>
<li>Locate <strong>Use secure DNS to specify how to lookup the network address for websites</strong>.</li>
<li>Enable the setting.</li>
<li>Select the option to choose a service provider or enter a custom provider.</li>
<li>Enter the following URL:</li>
</ol>

<pre><code>https://freedns.controld.com/p2</code></pre>

<p>Save the setting if required, then restart Edge or open a new browser tab.</p>

<h2>Step 3: Configure Control D on Android</h2>

<p>You can also use Control D on an Android phone through the Private DNS feature.</p>

<ol>
<li>Open your Android phone's Settings.</li>
<li>Search for <strong>Private DNS</strong>.</li>
<li>Choose Private DNS provider hostname.</li>
<li>Enter the following hostname:</li>
</ol>

<pre><code>p2.freedns.controld.com</code></pre>

<p>Save the setting and reconnect to the internet if necessary. The exact menu names may differ depending on your Android phone manufacturer.</p>

<h2>Step 4: Test Your Control D DNS Configuration</h2>

<p>After configuring DNS, you can use Windows PowerShell to check which DNS resolver is responding.</p>

<ol>
<li>Open the Start menu.</li>
<li>Search for PowerShell.</li>
<li>Open Windows PowerShell.</li>
<li>Run this command:</li>
</ol>

<pre><code>nslookup verify.controld.com</code></pre>

<p>In my Windows configuration, the DNS server was shown as <strong>p2.freedns.controld.com</strong>, with the address <strong>76.76.2.2</strong>.</p>

<p>This is a useful check that the DNS lookup is reaching the expected resolver. However, it does not by itself prove that every application is using encrypted DNS. Browser settings, VPNs and other network configurations can affect DNS traffic.</p>

<h2>Benefits of Using Control D</h2>

<ul>
<li>Helps block access to many known advertising domains.</li>
<li>Can reduce requests to known tracking domains.</li>
<li>Can help block domains associated with malicious activity.</li>
<li>Supports DNS-over-HTTPS on compatible devices and browsers.</li>
<li>Offers a way to configure DNS filtering without installing a traditional browser extension.</li>
</ul>

<h2>Important Things to Remember</h2>

<p>Control D DNS filtering does not guarantee that every advertisement will disappear. It also cannot replace antivirus software, operating-system updates or careful online behaviour.</p>

<p>Some websites may not work correctly when certain domains are blocked. If you experience problems, temporarily switch to your previous DNS settings to troubleshoot.</p>

<p>Also remember that configuring DNS in Windows and configuring Secure DNS in Edge are separate settings. A browser may use its own DNS configuration rather than the Windows network resolver.</p>

<h2>Final Thoughts</h2>

<p>Setting up Control D Free DNS on Windows 11, Microsoft Edge and Android is a practical way to explore DNS-based privacy and filtering. The configuration is straightforward, and you can test it using PowerShell.</p>

<p>I have shared the settings I used so that other beginners can follow the process and learn how DNS filtering works.</p>

<p><strong>Have you tried Control D DNS? Share your experience and questions in the comments.</strong></p>

<p>For more practical technology tutorials, blogging advice and online business guides, keep visiting <a href="https://www.kapyamarket.co.za/">Kapya Market</a>.</p>
