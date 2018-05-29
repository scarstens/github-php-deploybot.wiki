Welcome to the github-php-deploybot wiki!

## Config Example - Multisite

```php
<?php
error_reporting( E_ALL & ~E_NOTICE );

$subdomain_helper = [
	'fansided',
	'fortune',
	'essence',
	'money',
	'health',
	'motto',
	'time',
	'pesp',
	'dcmscore',
	'travelandleisure',
	'foodandwine',
	'costalliving',
	'myrecipes',
	'sunset',
	'realsimple',
	'people',
	'golf',
	'departures',
	'xojane',
	'cookinglight',
	'life',
	'sportsillustrated',
	'siforkids',
	'ew',
	'instyle',
	'southernliving',
	'coastalliving',
];

$blog_map = [ 'timespringboard.com' => 'timespringboard.staging.p104.sites.pressdns.com' ];
$cli_cmds = [
	'wp user create ticpstagingops ticpstagingops@timespringboard.com --role=administrator --url=timespringboard.staging.p104.sites.pressdns.com --user_pass=itstimetomoveforward',
	'wp super-admin add ticpstagingops',
];

// Build out standard output for each subdomain
foreach ( $subdomain_helper as $subomdain ) {
	$blog_map["$subomdain.timespringboard.com"] = "$subomdain.timespringboard.staging.p104.sites.pressdns.com";
	$cli_cmds[]                                 = 'wp user create ' . $subomdain . 'contrib ' . $subomdain . 'contrib@timespringboard.com --role=subscriber --url=timespringboard.staging.p104.sites.pressdns.com --user_pass=TSB' . $subomdain . 'PW~staging';
	$cli_cmds[]                                 = 'wp user set-role ' . $subomdain . 'contrib@timespringboard.com editor --url=' . $subomdain . '.timespringboard.staging.p104.sites.pressdns.com';
}
return [
	'source'        => '/data/s29063/dom18622/',
	'dest'          => '/data/s29065/dom19337/',
	'target-host'   => 'fansided-test1.pagelydev.com',
	'multisite'     => true,
	'only-recent'   => false,
	'skip-files'    => false,
	'scheme'        => 'https',
	'blogmap'       => $blog_map,
	'copy'          => [
		'wp-config.php' => '/httpdocs/wp-config.php',
	],
	'options'       => [
		'home'               => 'http://timespringboard.staging.p104.sites.pressdns.com',
		'siteurl'            => 'http://timespringboard.staging.p104.sites.pressdns.com',
		'pagely_cdn_enabled' => 0,
	],
	'ignore-paths'  => [
		'wp-content/uploads/',
		'wp-content/blogs.dir/',
		'wp-content/assets/audio/',
		'wp-content/assets/gif/',
	],
	'ignore-tables' => [
		'wp_rest_cache',
	],
	'emailwhendone' => [
		'techteam@timespringboard.com',
	],
	'cmds'          => $cli_cmds,
];
```

## Code Example - Complex (FanSided)

```php
<?php
error_reporting( E_ALL & ~E_NOTICE );
return [
	'source' => '/data/s29063/dom15657/',
	'dest' => '/data/s29065/dom17481/',
	'target-host' => 'fansided-test1.pagelydev.com',
	'multisite' => true,
	'only-recent' => true,
//	'skip-files' => true,
	'blogmap' => [
		'fansidedblogs.com'      => 'fansidedblogs.staging.p104.sites.pressdns.com',
		'fansided.com'           => 'fansided.staging.p104.sites.pressdns.com',
		'arrowheadaddict.com'    => 'arrowheadaddict.staging.p104.sites.pressdns.com',
//		'kckingdom.com'          => 'kckingdom.staging.p104.sites.pressdns.com',
		'netflixlife.com'        => 'netflixlife.staging.p104.sites.pressdns.com',
//		'localpov.com'           => 'localpov.staging.p104.sites.pressdns.com',
//		'paininthearsenal.com'   => 'paininthearsenal.staging.p104.sites.pressdns.com',
//		'venomstrikes.com'       => 'venomstrikes.staging.p104.sites.pressdns.com',
//		'hoopshabit.com'         => 'hoopshabit.staging.p104.sites.pressdns.com',
//		'valleyofthesuns.com'    => 'valleyofthesuns.staging.p104.sites.pressdns.com',
//		'bustingbrackets.com'    => 'bustingbrackets.staging.p104.sites.pressdns.com',
//		'saturdayblitz.com'      => 'saturdayblitz.staging.p104.sites.pressdns.com',
//		'bamahammer.com'         => 'bamahammer.staging.p104.sites.pressdns.com',
//		'mlsmultiplex.com'       => 'mlsmultiplex.staging.p104.sites.pressdns.com',
//		'dorksideoftheforce.com' => 'dorksideoftheforce.staging.p104.sites.pressdns.com',
//		'undeadwalking.com'      => 'undeadwalking.staging.p104.sites.pressdns.com',
//		'thelandryhat.com'       => 'thelandryhat.staging.p104.sites.pressdns.com',
//		'cagepages.com'          => 'cagepages.staging.p104.sites.pressdns.com',
		'draftday.fansided.com'  => 'draftday.fansided.staging.p104.sites.pressdns.com',
//		'beyondtheflag.com'	 => 'beyondtheflag.fansided.staging.p104.sites.pressdns.com',
//		'flicksided.com'         => 'flicksided.fansided.staging.p104.sites.pressdns.com',
//		'hiddenremote.com'       => 'hiddenremote.fansided.staging.p104.sites.pressdns.com',
	],
	'limit-to-multisite' => [
		229,
		130,
		220,
		340,
		381,
		209,
		8,
		307,
		69,
		184,
		194,
		187,
		330,
		319,
		318,
		129,
		119,
		371,
		243,	
		277,
		280,
	],
	'copy' => [
		'wp-config.php' => '/httpdocs/wp-config.php',
	],
	'options' => [
		'home' => 'http://fansidedblogs.staging.p104.sites.pressdns.com',
		'siteurl' => 'http://fansidedblogs.staging.p104.sites.pressdns.com',
		'pagely_cdn_enabled' => 0,
	],
	'ignore-paths' => [
		'wp-content/uploads/',
		'wp-content/blogs.dir/',
		'wp-content/assets/audio/',
		'wp-content/assets/gif/',
	],
	'ignore-tables' => [
		'wp_rest_cache',
		// named liked they are post tables, but they aren't
		'api_posts',
                'wp_105_sfposts',
	],
	'emailwhendone' => [
		'techteam@fansided.com',
	]
];
```