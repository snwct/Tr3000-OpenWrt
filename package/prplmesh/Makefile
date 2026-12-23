include $(TOPDIR)/rules.mk

PKG_NAME:=prplmesh
PKG_VERSION:=4.3.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://gitlab.com/prpl-foundation/prplmesh/prplMesh.git
PKG_SOURCE_VERSION:=d2a03622246a441000609735852ce0e486b68338
PKG_MIRROR_HASH:=skip
PKG_BUILD_DIR:=$(BUILD_DIR)/prplMesh-$(PKG_VERSION)

PKG_MAINTAINER:=prpl Foundation
PKG_LICENSE:=BSD-2-Clause-Patent
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1
CMAKE_BINARY_SUBDIR:=build

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/prplmesh
  SECTION:=net
  CATEGORY:=Network
  TITLE:=prplMesh EasyMesh (Multi-AP) controller and agent
  URL:=https://gitlab.com/prpl-foundation/prplmesh/prplMesh
  DEPENDS:= \
	+libstdcpp \
	+libpthread \
	+librt \
	+libjson-c \
	+libopenssl \
	+libnl \
	+libuci \
	+uci \
	+libubus \
	+ubus \
	+libubox \
	+ebtables-nft \
	+getopt \
	+wpad-openssl \
	+hostapd-utils \
	+kmod-sched-core \
	+kmod-sched-act-vlan \
	+kmod-sched-flower \
	+kmod-sched-prio
endef

define Package/prplmesh/description
  prplMesh is an open-source implementation of Wi-Fi Alliance EasyMesh
  (Multi-AP) built in NL80211 + UCI mode for standard OpenWrt wireless stacks.
endef

CMAKE_OPTIONS += \
	-DTARGET_PLATFORM=openwrt \
	-DTARGET_PLATFORM_TYPE=turris-omnia \
	-DBWL_TYPE=NL80211 \
	-DENABLE_NBAPI=OFF \
	-DUSE_PRPLMESH_WHM=OFF \
	-DBUILD_TESTS=OFF \
	-DCMAKE_INSTALL_PREFIX=/opt/prplmesh \
	-DPLATFORM_BUILD_DIR=$(BUILD_DIR) \
	-DPLATFORM_STAGING_DIR=$(STAGING_DIR) \
	-DPLATFORM_INCLUDE_DIR=$(STAGING_DIR)/usr/include \
	-DPRPLMESH_REVISION=$(PKG_SOURCE_VERSION) \
	-DPRPLMESH_VERSION=$(PKG_VERSION) \
	-DPython3_EXECUTABLE=$(STAGING_DIR_HOST)/bin/python3 \
	-DCMAKE_CXX_FLAGS="-Wno-error=deprecated-declarations"

$(eval $(call TestHostCommand,python3-yaml, \
	Please install the Python3 YAML module (e.g. python3-yaml), \
	$(STAGING_DIR_HOST)/bin/python3 -c 'import yaml'))

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/lib
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/lib/libbml* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/include/beerocks/bml $(1)/usr/include/
endef

define Package/prplmesh/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_DIR) $(1)/opt/prplmesh
	$(INSTALL_DIR) $(1)/usr/lib
	$(INSTALL_BIN) ./files/etc/init.d/prplmesh $(1)/etc/init.d/
	$(INSTALL_BIN) ./files/etc/uci-defaults/99-prplmesh $(1)/etc/uci-defaults/
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/bin $(1)/opt/prplmesh/
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/scripts $(1)/opt/prplmesh/
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/lib/*.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/share $(1)/opt/prplmesh/
	$(CP) $(PKG_INSTALL_DIR)/opt/prplmesh/config $(1)/opt/prplmesh/
endef

$(eval $(call BuildPackage,prplmesh))
