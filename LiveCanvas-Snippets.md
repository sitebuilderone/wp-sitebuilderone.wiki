Welcome to the wp-sitebuilderone wiki!
```
Here is some code
```

## Services 

Loop example of services taxonomy

```
<section class="bg-light">
	<div class="container py-3 py-lg-5">
		<div class="row mb-5 text-center">
			<div class="col mw-10 mx-auto">
				<div class="lc-block mb-4">
					<div editable="rich">
						<h1 class="display-4 fw-bold ls-n1">Website Design Services</h1>
					</div>
				</div>
			</div>
		</div>
		<div class="lc-block">
			<tangible class="live-refresh">
				<div id="services-posts" class="d-grid gap-2 mw-8 mx-auto">
					<loop type="services" count="15" orderby="menu_order" order="asc">
						<div class="col-12 py-3">
							<div class="row align-items-center">
								<div class="col-lg mb-3 mb-lg-0">
									<if field="image">
										<img loading="lazy" src="{Field image_url size='thumbnail'}" srcset="{Field image_srcset}" sizes="{Field image_sizes}" class="img-fluid" alt="{Field image_alt}">
										<else><img loading="lazy" src="https://placehold.co/150" class="img-fluid" alt="Placeholder"></else>
									</if>
								</div>
								<div class="col-lg-9 mb-2 mb-lg-0">
									<div class="mw-4">
										<a class="fw-semibold" href="{Field url}">
											<h2>
												<field name="title"></field>
											</h2>
										</a>
										<p>
											<field name="excerpt"></field>
										</p>
									</div>
								</div>
							</div>
						</div>
					</loop>
				</div>
			</tangible>
		</div>
	</div>
</section>
```

