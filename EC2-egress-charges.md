<html><head></head><body><p>When an <strong>EC2 instance communicates with a public IP (including its own public IP or an external service)</strong>, <strong>you are charged for outbound data transfer to the Internet</strong>. Here's how it works and what you're paying for:</p>
<hr>
<h3>💸 <strong>What Are You Paying For?</strong></h3>
<p>You're paying for <strong>data egress</strong> — <strong>data leaving AWS to the public Internet</strong>, even if the destination is:</p>
<ul>
<li>
<p>A public IP on the same EC2 instance (loopback to itself via public IP)</p>
</li>
<li>
<p>Another EC2 instance in the same region (if using public IP instead of private IP)</p>
</li>
<li>
<p>A user/client on the Internet</p>
</li>
</ul>
<hr>
<h3>📊 <strong>Typical EC2 Public IP Data Transfer Pricing</strong></h3>
<p>(AWS prices may vary slightly by region)</p>

Type of Transfer | Price (USD per GB)
-- | --
Data transferred out to the Internet | $0.09/GB (first 10 TB)
Data transferred in from the Internet | Free
Data between EC2s using public IPs | Treated as Internet traffic = $0.09/GB
Data to CloudFront | Free (if in the same region)


<blockquote>
<p>💡 If you use <strong>private IPs</strong> or <strong>VPC endpoints</strong>, you avoid Internet data transfer charges.</p>
</blockquote>
<hr>
<h3>🧠 <strong>Key Gotchas</strong></h3>
<ul>
<li>
<p>If an EC2 instance communicates with <strong>another EC2 instance in the same VPC using its public IP</strong>, you're <strong>still billed as if it went out to the Internet</strong>.</p>
</li>
<li>
<p><strong>NAT Gateways</strong> add cost: $0.045/GB for traffic going through them, <strong>on top</strong> of EC2 data transfer costs.</p>
</li>
<li>
<p><strong>Elastic IPs</strong>:</p>
<ul>
<li>
<p>Data in: free</p>
</li>
<li>
<p>Data out: charged like public IP</p>
</li>
<li>
<p>Idle EIP: $0.005/hour when not associated with a running instance</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>📦 Example Scenario</h3>
<h4>Setup:</h4>
<ul>
<li>
<p>EC2 instance in <code inline="">us-east-1</code> communicates with an external API using public IP.</p>
</li>
<li>
<p>Monthly outbound data: 500 GB</p>
</li>
</ul>
<h4>Charges:</h4>
<ul>
<li>
<p>500 GB × $0.09/GB = <strong>$45.00/month</strong></p>
</li>
</ul>
<hr>
<h3>✅ Optimization Tips</h3>
<ul>
<li>
<p>Use <strong>private IPs</strong> within a VPC for inter-instance communication</p>
</li>
<li>
<p>Use <strong>VPC endpoints</strong> for S3/DynamoDB to avoid public transfer</p>
</li>
<li>
<p>Use <strong>CloudFront</strong> as a CDN to reduce direct Internet egress</p>
</li>
<li>
<p>Minimize use of <strong>NAT Gateway</strong> for heavy outbound workloads</p>
</li>
</ul>
<hr>



<h2>💡 Why AWS Charges for Egress but Not Ingress</h2>
<h3>1. 🧾 <strong>Outbound traffic costs AWS more</strong></h3>
<ul>
<li>
<p><strong>Egress = Data leaves AWS’s network</strong> and travels over the <strong>public Internet</strong> or <strong>peering networks</strong>.</p>
</li>
<li>
<p>This uses <strong>paid transit links</strong>, <strong>CDN interconnects</strong>, or <strong>ISP peering</strong>, which <strong>AWS has to pay for</strong>.</p>
</li>
<li>
<p>Ingress (data coming in) is <strong>less costly</strong> because:</p>
<ul>
<li>
<p>Incoming traffic is often initiated by the customer.</p>
</li>
<li>
<p>ISPs and partners often deliver it <strong>"for free" or at low cost</strong> to AWS (due to peering agreements).</p>
</li>
</ul>
</li>
</ul>
<h3>2. ⚖️ <strong>Economic and pricing strategy</strong></h3>
<ul>
<li>
<p>Free ingress encourages <strong>customers to upload more data into AWS</strong> (e.g., for backups, ingestion pipelines, ML training).</p>
</li>
<li>
<p>Charging for egress discourages <strong>massive downloads</strong>, which are costlier and potentially abusive (e.g., CDN abuse, scraper bots).</p>
</li>
<li>
<p>It creates <strong>lock-in incentives</strong>: once your data is in AWS, <strong>it's costly to move it out</strong>, which reduces churn.</p>
</li>
</ul>
<h3>3. 🌐 <strong>Tier-1 network bandwidth isn’t free</strong></h3>
<ul>
<li>
<p>AWS connects to global ISPs and data centers via <strong>transit providers</strong> (e.g., Level 3, Tata, NTT, etc.).</p>
</li>
<li>
<p>These providers charge AWS for high-volume outbound traffic — <strong>especially across regions or continents</strong>.</p>
</li>
<li>
<p>Outbound data to end users or other clouds incurs <strong>real per-GB costs</strong>, which AWS passes on to customers.</p>
</li>
</ul>
<hr>
<h2>💰 What Does Egress Cost AWS?</h2>
<p>AWS doesn't publish exact costs, but estimates and industry insights suggest:</p>

Item | Est. Cost to AWS (Per GB)
-- | --
Inter-region bandwidth (backbone) | ~$0.01 – $0.02
Transit to public Internet | ~$0.02 – $0.05
Peering and IX traffic | Often lower, but not free
Internal (same AZ/VPC) | Negligible (controlled infra)


<hr>
<p>Let me know if you'd like a student-friendly slide or exercise based on this!</p></body></html>