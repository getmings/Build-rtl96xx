include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-nikki-concord
PKG_VERSION:=1.0.0
PKG_RELEASE:=1
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-nikki-concord
  SECTION:=luci
  CATEGORY:=LuCI
  TITLE:=Nikki Concord
  DEPENDS:=+luci-base +rpcd-mod-ucode +ucode-mod-uci \
    +ca-bundle +curl +yq +busybox +ip-full +jsonfilter \
    +firewall4 +nftables-json +kmod-inet-diag \
    +kmod-nft-socket +kmod-nft-tproxy +kmod-tun +kmod-dummy
  PKGARCH:=aarch64_cortex-a53
endef

define Package/luci-app-nikki-concord/description
  Nikki Concord, packaged from the latest upstream AArch64 Cortex-A53 IPK.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	set -e; \
	API='https://api.github.com/repos/user-7392/nikki-concord/releases/latest'; \
	JSON="$$(curl -fsSL -H 'Accept: application/vnd.github+json' -H 'User-Agent: OpenWrt-CI' "$$API")"; \
	ASSET=$$(printf '%s' "$$JSON" | jq -r '.assets[] | select(.name | test("_aarch64_cortex-a53[.]ipk$$")) | [.name,.browser_download_url,(.digest // "")] | @tsv' | head -n1); \
	test -n "$$ASSET" || { echo 'No AArch64 Cortex-A53 IPK in latest Nikki Concord release' >&2; exit 1; }; \
	NAME=$$(printf '%s' "$$ASSET" | cut -f1); URL=$$(printf '%s' "$$ASSET" | cut -f2); DIGEST=$$(printf '%s' "$$ASSET" | cut -f3); \
	echo "Downloading latest Nikki Concord: $$NAME"; \
	curl -fL --retry 3 "$$URL" -o $(PKG_BUILD_DIR)/nikki-concord.ipk; \
	if [ -n "$$DIGEST" ]; then EXPECTED=$${DIGEST#sha256:}; \
	else \
		TAG=$$(printf '%s' "$$JSON" | jq -r '.tag_name'); \
		SUM_URL="https://github.com/user-7392/nikki-concord/releases/download/$$TAG/SHA256SUMS-$$TAG-all"; \
		EXPECTED=$$(curl -fsSL "$$SUM_URL" | awk -v n="$$NAME" '$$2==n || $$2=="*"n {print $$1; exit}'); \
	fi; \
	test -n "$$EXPECTED" || { echo 'Missing SHA256 for Nikki Concord IPK' >&2; exit 1; }; \
	printf '%s  %s\\n' "$$EXPECTED" '$(PKG_BUILD_DIR)/nikki-concord.ipk' | sha256sum -c -; \
	cd $(PKG_BUILD_DIR) && ar x nikki-concord.ipk; \
	test -f $(PKG_BUILD_DIR)/data.tar.gz || { echo 'IPK data.tar.gz missing' >&2; exit 1; }
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/luci-app-nikki-concord/install
	$(TAR) -xzf $(PKG_BUILD_DIR)/data.tar.gz -C $(1)
endef

$(eval $(call BuildPackage,luci-app-nikki-concord))
