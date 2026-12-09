#
# Board-specific calibration data (board-2.bin) for the JioRouter AX6000
# (JIDU6J11). The BDF is not yet distributed through the qca-wireless
# repository, so the two board files shipped with the vendor firmware are
# installed as an overlay:
#
#   - IPQ9574/hw1.0  : integrated AHB radio (2.4 GHz)
#   - QCN9074/hw1.0  : discrete PCIe radio (5 GHz)
#
# Both blob files carry the bus=qmi-chip-id=0,qmi-board-id=255,variant=JIDU6J11
# board name selected by the qcom,ath11k-calibration-variant device tree
# property.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=ipq-wifi-jiorouter_ax6000-jidu6j11
PKG_RELEASE:=1
PKG_LICENSE:=Proprietary

include $(INCLUDE_DIR)/package.mk

define Package/ipq-wifi-jiorouter_ax6000-jidu6j11
  SUBMENU:=ath10k Board-Specific Overrides
  SECTION:=firmware
  CATEGORY:=Firmware
  DEPENDS:=@TARGET_qualcommbe +ath11k-firmware-qcn9074
  TITLE:=board-2.bin Overrides for JioRouter AX6000 (JIDU6J11)
endef

define Package/ipq-wifi-jiorouter_ax6000-jidu6j11/description
The JioRouter AX6000 (JIDU6J11) requires board-specific reference
("cal") data that is not yet present in the upstream wireless firmware
distribution. This package supplies the board-2.bin files for both the
integrated IPQ9574 radio and the QCN9074 PCIe radio.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/ipq-wifi-jiorouter_ax6000-jidu6j11/install-overlay
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/IPQ9574/hw1.0
	$(INSTALL_DATA) $(CURDIR)/files/board-2.bin $(1)/lib/firmware/ath11k/IPQ9574/hw1.0/board-2.bin
	$(INSTALL_DIR) $(1)/lib/firmware/ath11k/QCN9074/hw1.0
	$(INSTALL_DATA) $(CURDIR)/files/board-2-qcn9074.bin $(1)/lib/firmware/ath11k/QCN9074/hw1.0/board-2.bin
endef

$(eval $(call BuildPackage,ipq-wifi-jiorouter_ax6000-jidu6j11))
