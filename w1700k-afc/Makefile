# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=w1700k-afc
PKG_VERSION:=1.0.0
PKG_RELEASE:=4

PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/w1700k-afc
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=WirelessAPD
  TITLE:=AFC identity and location for the Gemtek W1700K
  URL:=https://github.com/smazurov/w1700k-afcd
  DEPENDS:=@TARGET_airoha_an7581 +afcd +openssl-util \
	+ucode +ucode-mod-fs +ucode-mod-math +ucode-mod-uci
  PKGARCH:=all
endef

define Package/w1700k-afc/description
  Gives hostapd what it needs to request 6 GHz standard power (AFC) grants on a
  Gemtek W1700K: the certificate, serial number and FCC ID stored in the router,
  and its position from the built-in GPS receiver.
endef

define Package/w1700k-afc/conffiles
/etc/config/w1700k-afc
endef

define Build/Compile
endef

define Package/w1700k-afc/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/etc/init.d $(1)/etc/config
	$(INSTALL_BIN) ./files/w1700k-identity $(1)/usr/sbin/w1700k-identity
	$(INSTALL_BIN) ./files/w1700k-afc $(1)/usr/sbin/w1700k-afc
	$(INSTALL_BIN) ./files/w1700k-afc.init $(1)/etc/init.d/w1700k-afc
	$(INSTALL_CONF) ./files/w1700k-afc.config $(1)/etc/config/w1700k-afc
endef

$(eval $(call BuildPackage,w1700k-afc))
