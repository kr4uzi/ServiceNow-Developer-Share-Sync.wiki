# Scan for NOW Share packages
Run this script to scan your instance for installed (outdated and up-to-date) packages from the ServiceNow Developer Share:
```javascript
var pkgs = getPkgHashes();
var hashToPkgVer = buildUpdateSetHashMap(pkgs);
scanUpdateSets(hashToPkgVer);
pkgs.forEach(function (pkg) {
	if (!pkg.installed) {
		return;
	}

	if (pkg.versions[pkg.versions.length - 1].installed) {
		gs.info('Detected up-to-date package: ' + pkg.name);
	} else {
		gs.info('Detected outdated package: ' + pkg.name
			+ '\nPlease visit https://developer.servicenow.com/connect.do#!/share/contents/' + pkg.id
		);
	}
});

function scanUpdateSets(updateSetHashMap) {
	var updateSetGr = new GlideRecord('sys_update_set');
	updateSetGr.orderByDesc('sys_created_on');
	updateSetGr.query();
	while (updateSetGr.next()) {
		var hashes = [];
		var updateGr = new GlideRecord('sys_update_xml');
		updateGr.addQuery('update_set', updateSetGr.sys_id);
		updateGr.query();
		while (updateGr.next()) {
			if (updateGr.payload_hash) hashes.push(updateGr.payload_hash.toString());
			else hashes.push(new GlideDigest().getSHA256Hex(updateGr.payload.toString()));
		}

		var hash = hashes.length && new GlideDigest().getSHA256Hex(hashes.sort().join(','));
		//gs.info(updateSetGr.sys_id + '/' + hash + '/' + updateSetGr.name);
		if (hash && hash in updateSetHashMap) {			
			var pkgVer = updateSetHashMap[hash];
			pkgVer.installed = true;
			pkgVer.pkg.installed = true;
		}
	}
}

function buildUpdateSetHashMap(pkgHashes) {
	var hashToPkgVer = {};
	pkgHashes.forEach(function (pkg){
		pkg.versions.forEach(function (ver) {
			ver.pkg = pkg;
			hashToPkgVer[ver.hash] = ver;
		});
	});

	return hashToPkgVer;
}

function getPkgHashes(token) {
	var req = new sn_ws.RESTMessageV2();
	req.setHttpMethod('get');
	req.setEndpoint('https://api.github.com/repos/IntruxGmbH/ServiceNow-Developer-Share-Sync/contents/packages.json');
	if (token) {
		req.setRequestHeader('Authorization', 'Bearer ' + token);
	}

	var resp = req.execute();
	if (resp.haveError()) {
		throw new Error('Failed to retrieve packages: ' + resp.getErrorMessage() + '(' + resp.getErrorCode() + ')');
	}

	return JSON.parse(GlideStringUtil.base64Decode(JSON.parse(resp.getBody()).content));
}
```