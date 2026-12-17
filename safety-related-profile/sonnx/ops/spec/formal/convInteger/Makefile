# ==========================================================
# Makefile pour la vérification formelle de l'opération 'ConvInteger'
# Ce Makefile est exécuté depuis : ops/spec/formal/ConvInteger/
# ==========================================================

.PHONY: prove update clean
#Directories 
DOC_DIR = ../../../code/convInteger/generated_doc
CODE_DIR = ../../../code/convInteger/generated_code/c_code


# ==========================================================
# CIBLES
# ==========================================================

# --- Vérification des preuves ---
prove:
	@echo "------------------------------------------"
	@echo "--- Proofs for 'ConvInteger' operation"
	@echo "------------------------------------------"
	@why3find prove *.mlw -l -s -x

# --- Mise à jour des sessions Why3 ---
update:
	@echo "------------------------------------------"
	@echo "--- Update Proofs for 'ConvInteger'"
	@echo "------------------------------------------"
	@why3find prove *.mlw -l -s -x -m

doc:
	@echo "------------------------------------------"
	@echo "--- Documentation"
	@echo "------------------------------------------"
	@rm -fr html
	@why3find doc *.mlw -t "ConvInteger operator" -o $(DOC_DIR)
EXTRACT = -D c -D cdriver.drv -L . --modular --interface -o $(CODE_DIR) 
lib:
	@echo "------------------------------------------"
	@echo "--- Extraction"
	@echo "------------------------------------------"
	@rm -fr $(CODE_DIR)
	@why3 extract $(EXTRACT) \
		tensor.libvector.CIndex \
		tensorint.libtensor_int.CTensorInt8 \
		tensorint.libtensor_int.CTensorUInt8 \
		tensorint.libtensor_int.CTensorInt32 \
		convInteger.COPConvInteger
	@cd $(CODE_DIR) && gcc -c *.c
	@find $(CODE_DIR) -type f | sort

# --- Nettoyage des fichiers générés ---
clean:
	rm -rf $(CODE_DIR)
	rm -rf $(DOC_DIR)
