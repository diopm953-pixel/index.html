
import React, { useState, useMemo, createContext, useContext, useEffect } from 'react';
import { Search, ShoppingBag, User, Heart, Star, Filter, X, Plus, Minus, Eye, CreditCard, LogIn, LogOut, Menu, ChevronDown, Truck, Shield, ArrowRight, MapPin, Phone, Mail } from 'lucide-react';

// Context pour la gestion globale de l'état
const AppContext = createContext();

const AppProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [cart, setCart] = useState([]);
  const [wishlist, setWishlist] = useState([]);
  const [orders, setOrders] = useState([]);
  const [notifications, setNotifications] = useState([]);

  // Simuler une API - dans un vrai projet, ça serait des calls API
  const login = async (email, password) => {
    // Simulation d'authentification
    if (email && password) {
      const userData = {
        id: 1,
        name: 'Utilisateur Demo',
        email: email,
        avatar: 'https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=100&h=100&fit=crop&crop=face'
      };
      setUser(userData);
      addNotification('Connexion réussie !', 'success');
      return { success: true, user: userData };
    }
    return { success: false, error: 'Email ou mot de passe incorrect' };
  };

  const logout = () => {
    setUser(null);
    setCart([]);
    setWishlist([]);
    addNotification('Déconnexion réussie', 'info');
  };

  const addNotification = (message, type = 'info') => {
    const notification = {
      id: Date.now(),
      message,
      type,
      timestamp: new Date()
    };
    setNotifications(prev => [...prev, notification]);
    
    // Auto-remove après 5 secondes
    setTimeout(() => {
      setNotifications(prev => prev.filter(n => n.id !== notification.id));
    }, 5000);
  };

  const addToCart = (product, quantity = 1) => {
    setCart(prev => {
      const existing = prev.find(item => item.id === product.id);
      if (existing) {
        return prev.map(item =>
          item.id === product.id
            ? { ...item, quantity: item.quantity + quantity }
            : item
        );
      }
      return [...prev, { ...product, quantity }];
    });
    addNotification(`${product.name} ajouté au panier`, 'success');
  };

  const processOrder = async (orderData) => {
    // Simulation du paiement
    await new Promise(resolve => setTimeout(resolve, 2000));
    
    const order = {
      id: Date.now(),
      items: [...cart],
      total: cart.reduce((sum, item) => sum + (item.price * item.quantity), 0),
      status: 'confirmed',
      date: new Date(),
      ...orderData
    };
    
    setOrders(prev => [...prev, order]);
    setCart([]);
    addNotification('Commande confirmée !', 'success');
    return order;
  };

  return (
    <AppContext.Provider value={{
      user, setUser, login, logout,
      cart, setCart, addToCart,
      wishlist, setWishlist,
      orders, processOrder,
      notifications, addNotification
    }}>
      {children}
    </AppContext.Provider>
  );
};

const useApp = () => {
  const context = useContext(AppContext);
  if (!context) {
    throw new Error('useApp must be used within AppProvider');
  }
  return context;
};

// Composant de notification
const NotificationCenter = () => {
  const { notifications } = useApp();

  return (
    <div className="fixed top-4 right-4 z-50 space-y-2">
      {notifications.map(notification => (
        <div
          key={notification.id}
          className={`px-4 py-3 rounded-lg shadow-lg transform transition-all duration-500 ${
            notification.type === 'success' ? 'bg-green-500 text-white' :
            notification.type === 'error' ? 'bg-red-500 text-white' :
            'bg-blue-500 text-white'
          } animate-slide-in`}
        >
          {notification.message}
        </div>
      ))}
    </div>
  );
};

// Composant d'authentification moderne
const AuthModal = ({ isOpen, onClose, mode = 'login' }) => {
  const [currentMode, setCurrentMode] = useState(mode);
  const [formData, setFormData] = useState({ email: '', password: '', name: '' });
  const [loading, setLoading] = useState(false);
  const { login, addNotification } = useApp();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    
    if (currentMode === 'login') {
      const result = await login(formData.email, formData.password);
      if (result.success) {
        onClose();
      } else {
        addNotification(result.error, 'error');
      }
    } else {
      // Simulation d'inscription
      await new Promise(resolve => setTimeout(resolve, 1500));
      const result = await login(formData.email, formData.password);
      if (result.success) {
        onClose();
      }
    }
    
    setLoading(false);
  };

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4 backdrop-blur-sm">
      <div className="bg-white rounded-2xl max-w-md w-full p-8 transform transition-all">
        <div className="flex justify-between items-center mb-6">
          <h2 className="text-2xl font-bold">
            {currentMode === 'login' ? 'Connexion' : 'Inscription'}
          </h2>
          <button onClick={onClose} className="p-2 hover:bg-gray-100 rounded-full">
            <X className="w-5 h-5" />
          </button>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4">
          {currentMode === 'register' && (
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-2">Nom</label>
              <input
                type="text"
                className="w-full px-4 py-3 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-black"
                value={formData.name}
                onChange={(e) => setFormData(prev => ({...prev, name: e.target.value}))}
                required
              />
            </div>
          )}
          
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-2">Email</label>
            <input
              type="email"
              className="w-full px-4 py-3 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-black"
              value={formData.email}
              onChange={(e) => setFormData(prev => ({...prev, email: e.target.value}))}
              required
            />
          </div>

          <div>
            <label className="block text-sm font-medium text-gray-700 mb-2">Mot de passe</label>
            <input
              type="password"
              className="w-full px-4 py-3 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-black"
              value={formData.password}
              onChange={(e) => setFormData(prev => ({...prev, password: e.target.value}))}
              required
            />
          </div>

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-black hover:bg-gray-800 text-white py-3 rounded-xl font-medium transition-colors disabled:opacity-50"
          >
            {loading ? 'Chargement...' : (currentMode === 'login' ? 'Se connecter' : "S'inscrire")}
          </button>
        </form>

        <div className="mt-6 text-center">
          <button
            onClick={() => setCurrentMode(currentMode === 'login' ? 'register' : 'login')}
            className="text-sm text-gray-600 hover:text-black"
          >
            {currentMode === 'login' 
              ? "Pas de compte ? S'inscrire" 
              : 'Déjà un compte ? Se connecter'}
          </button>
        </div>
      </div>
    </div>
  );
};

// Composant de recherche avancée
const AdvancedSearch = ({ isOpen, onClose, onSearch }) => {
  const [filters, setFilters] = useState({
    category: 'tous',
    minPrice: '',
    maxPrice: '',
    rating: '',
    inStock: false,
    colors: []
  });

  const handleSearch = () => {
    onSearch(filters);
    onClose();
  };

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
      <div className="bg-white rounded-2xl max-w-lg w-full p-6">
        <div className="flex justify-between items-center mb-6">
          <h2 className="text-xl font-semibold">Recherche avancée</h2>
          <button onClick={onClose} className="p-2 hover:bg-gray-100 rounded-full">
            <X className="w-5 h-5" />
          </button>
        </div>

        <div className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-2">Prix (F CFA)</label>
            <div className="flex space-x-2">
              <input
                type="number"
                placeholder="Min"
                className="flex-1 px-3 py-2 border rounded-lg"
                value={filters.minPrice}
                onChange={(e) => setFilters(prev => ({...prev, minPrice: e.target.value}))}
              />
              <input
                type="number"
                placeholder="Max"
                className="flex-1 px-3 py-2 border rounded-lg"
                value={filters.maxPrice}
                onChange={(e) => setFilters(prev => ({...prev, maxPrice: e.target.value}))}
              />
            </div>
          </div>

          <div>
            <label className="block text-sm font-medium mb-2">Note minimum</label>
            <select 
              className="w-full px-3 py-2 border rounded-lg"
              value={filters.rating}
              onChange={(e) => setFilters(prev => ({...prev, rating: e.target.value}))}
            >
              <option value="">Toutes les notes</option>
              <option value="4">4+ étoiles</option>
              <option value="3">3+ étoiles</option>
              <option value="2">2+ étoiles</option>
            </select>
          </div>

          <div>
            <label className="flex items-center space-x-2">
              <input
                type="checkbox"
                checked={filters.inStock}
                onChange={(e) => setFilters(prev => ({...prev, inStock: e.target.checked}))}
              />
              <span className="text-sm">En stock uniquement</span>
            </label>
          </div>

          <div className="flex space-x-2">
            <button
              onClick={() => setFilters({category: 'tous', minPrice: '', maxPrice: '', rating: '', inStock: false, colors: []})}
              className="flex-1 px-4 py-2 border border-gray-200 rounded-lg hover:bg-gray-50"
            >
              Réinitialiser
            </button>
            <button
              onClick={handleSearch}
              className="flex-1 px-4 py-2 bg-black text-white rounded-lg hover:bg-gray-800"
            >
              Rechercher
            </button>
          </div>
        </div>
      </div>
    </div>
  );
};

// Composant de checkout avec paiement
const CheckoutModal = ({ isOpen, onClose }) => {
  const [step, setStep] = useState(1);
  const [loading, setLoading] = useState(false);
  const [paymentData, setPaymentData] = useState({
    cardNumber: '',
    expiryDate: '',
    cvv: '',
    name: '',
    address: '',
    city: '',
    phone: ''
  });
  const { cart, processOrder, addNotification } = useApp();

  const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  const shipping = 2000;
  const grandTotal = total + shipping;

  const handlePayment = async () => {
    setLoading(true);
    try {
      await processOrder(paymentData);
      onClose();
      setStep(1);
      addNotification('Paiement effectué avec succès !', 'success');
    } catch (error) {
      addNotification('Erreur lors du paiement', 'error');
    }
    setLoading(false);
  };

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
      <div className="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto">
        <div className="p-6">
          <div className="flex justify-between items-center mb-6">
            <h2 className="text-2xl font-semibold">Finaliser la commande</h2>
            <button onClick={onClose} className="p-2 hover:bg-gray-100 rounded-full">
              <X className="w-5 h-5" />
            </button>
          </div>

          {/* Étapes */}
          <div className="flex mb-8">
            {[1, 2].map((stepNumber) => (
              <div key={stepNumber} className="flex items-center flex-1">
                <div className={`w-8 h-8 rounded-full flex items-center justify-center ${
                  step >= stepNumber ? 'bg-black text-white' : 'bg-gray-200'
                }`}>
                  {stepNumber}
                </div>
                <span className={`ml-2 ${step >= stepNumber ? 'text-black' : 'text-gray-400'}`}>
                  {stepNumber === 1 ? 'Livraison' : 'Paiement'}
                </span>
                {stepNumber < 2 && <div className="flex-1 h-0.5 bg-gray-200 mx-4" />}
              </div>
            ))}
          </div>

          {step === 1 ? (
            <div className="space-y-4">
              <h3 className="text-lg font-semibold">Informations de livraison</h3>
              <div className="grid grid-cols-2 gap-4">
                <input
                  type="text"
                  placeholder="Nom complet"
                  className="px-4 py-3 border rounded-xl"
                  value={paymentData.name}
                  onChange={(e) => setPaymentData(prev => ({...prev, name: e.target.value}))}
                />
                <input
                  type="tel"
                  placeholder="Téléphone"
                  className="px-4 py-3 border rounded-xl"
                  value={paymentData.phone}
                  onChange={(e) => setPaymentData(prev => ({...prev, phone: e.target.value}))}
                />
              </div>
              <input
                type="text"
                placeholder="Adresse complète"
                className="w-full px-4 py-3 border rounded-xl"
                value={paymentData.address}
                onChange={(e) => setPaymentData(prev => ({...prev, address: e.target.value}))}
              />
              <input
                type="text"
                placeholder="Ville"
                className="w-full px-4 py-3 border rounded-xl"
                value={paymentData.city}
                onChange={(e) => setPaymentData(prev => ({...prev, city: e.target.value}))}
              />
              
              <div className="mt-6 pt-6 border-t">
                <div className="space-y-2 text-sm">
                  <div className="flex justify-between">
                    <span>Sous-total:</span>
                    <span>{total.toLocaleString()} F</span>
                  </div>
                  <div className="flex justify-between">
                    <span>Livraison:</span>
                    <span>{shipping.toLocaleString()} F</span>
                  </div>
                  <div className="flex justify-between font-semibold text-lg">
                    <span>Total:</span>
                    <span>{grandTotal.toLocaleString()} F</span>
                  </div>
                </div>
              </div>

              <button
                onClick={() => setStep(2)}
                className="w-full bg-black text-white py-3 rounded-xl font-medium"
              >
                Continuer vers le paiement
              </button>
            </div>
          ) : (
            <div className="space-y-4">
              <h3 className="text-lg font-semibold">Paiement sécurisé</h3>
              
              <div className="grid grid-cols-1 gap-4">
                <input
                  type="text"
                  placeholder="Numéro de carte"
                  className="px-4 py-3 border rounded-xl"
                  value={paymentData.cardNumber}
                  onChange={(e) => setPaymentData(prev => ({...prev, cardNumber: e.target.value}))}
                />
                <div className="grid grid-cols-2 gap-4">
                  <input
                    type="text"
                    placeholder="MM/AA"
                    className="px-4 py-3 border rounded-xl"
                    value={paymentData.expiryDate}
                    onChange={(e) => setPaymentData(prev => ({...prev, expiryDate: e.target.value}))}
                  />
                  <input
                    type="text"
                    placeholder="CVV"
                    className="px-4 py-3 border rounded-xl"
                    value={paymentData.cvv}
                    onChange={(e) => setPaymentData(prev => ({...prev, cvv: e.target.value}))}
                  />
                </div>
              </div>

              <div className="flex items-center space-x-2 text-sm text-gray-600">
                <Shield className="w-4 h-4" />
                <span>Paiement sécurisé SSL</span>
              </div>

              <div className="flex space-x-2">
                <button
                  onClick={() => setStep(1)}
                  className="flex-1 px-4 py-3 border rounded-xl"
                >
                  Retour
                </button>
                <button
                  onClick={handlePayment}
                  disabled={loading}
                  className="flex-1 bg-black text-white py-3 rounded-xl font-medium disabled:opacity-50"
                >
                  {loading ? 'Traitement...' : `Payer ${grandTotal.toLocaleString()} F`}
                </button>
              </div>
            </div>
          )}
        </div>
      </div>
    </div>
  );
};

// Composant principal
const EcommerceApp = () => {
  // Données produits étendues
  const products = [
    // Vêtements Femme
    { id: 1, name: "Robe d'été fleurie", category: "vetements-femme", price: 25000, image: "https://images.unsplash.com/photo-1515372039744-b8f02a3ae446?w=300&h=400&fit=crop", rating: 4.5, inStock: true, colors: ['#000000', '#ffffff', '#ff6b6b'], description: "Robe légère parfaite pour l'été, avec imprimé floral délicat." },
    { id: 2, name: "Blouse en soie", category: "vetements-femme", price: 35000, image: "https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=300&h=400&fit=crop", rating: 4.8, inStock: true, colors: ['#ffeaa7', '#74b9ff', '#fd79a8'], description: "Blouse élégante en soie naturelle, coupe moderne." },
    { id: 3, name: "Jean slim taille haute", category: "vetements-femme", price: 22000, image: "https://images.unsplash.com/photo-1541099649105-f69ad21f3246?w=300&h=400&fit=crop", rating: 4.3, inStock: false, colors: ['#0984e3', '#636e72'], description: "Jean coupe ajustée, taille haute, matière stretch confortable." },
    { id: 13, name: "Robe noire élégante", category: "vetements-femme", price: 42000, image: "https://images.unsplash.com/photo-1596783074918-c84cb06531ca?w=300&h=400&fit=crop", rating: 4.7, inStock: true, colors: ['#2d3436', '#ffffff'], description: "Robe de soirée sophistiquée, coupe ajustée." },
    { id: 14, name: "Ensemble deux pièces", category: "vetements-femme", price: 48000, image: "https://images.unsplash.com/photo-1582142306909-195724d33d9f?w=300&h=400&fit=crop", rating: 4.6, inStock: true, colors: ['#fd79a8', '#74b9ff'], description: "Ensemble coordonné moderne, parfait pour le bureau." },
    
    // Maillots de Football
    { id: 4, name: "Maillot PSG domicile 2024", category: "maillots-football", price: 28000, image: "https://images.unsplash.com/photo-1551698618-1dfe5d97d256?w=300&h=400&fit=crop", rating: 4.2, inStock: true, colors: ['#0984e3', '#d63031'], description: "Maillot officiel PSG saison 2024, technologie Dri-FIT." },
    { id: 5, name: "Maillot Real Madrid", category: "maillots-football", price: 27000, image: "https://images.unsplash.com/photo-1574629810360-7efbbe195018?w=300&h=400&fit=crop", rating: 4.7, inStock: true, colors: ['#ffffff', '#ffeaa7'], description: "Maillot domicile Real Madrid, coupe athlétique." },
    { id: 6, name: "Maillot FC Barcelone", category: "maillots-football", price: 29000, image: "https://images.unsplash.com/photo-1579952363873-27d3bfad9c0d?w=300&h=400&fit=crop", rating: 4.4, inStock: true, colors: ['#d63031', '#0984e3'], description: "Maillot Barça avec design traditionnel blaugrana." },
    
    // Décoration
    { id: 7, name: "Vase céramique artisanal", category: "decoration", price: 15000, image: "https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?w=300&h=400&fit=crop", rating: 4.6, inStock: true, colors: ['#ffffff', '#ddd'], description: "Vase en céramique fait main, design contemporain." },
    { id: 8, name: "Tableau abstrait moderne", category: "decoration", price: 45000, image: "https://images.unsplash.com/photo-1541961017774-22349e4a1262?w=300&h=400&fit=crop", rating: 4.5, inStock: true, colors: ['#ff7675', '#74b9ff'], description: "Œuvre d'art moderne sur toile, format 60x80cm." },
    { id: 9, name: "Coussin velours premium", category: "decoration", price: 12000, image: "https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=300&h=400&fit=crop", rating: 4.1, inStock: true, colors: ['#fd79a8', '#fdcb6e'], description: "Coussin en velours doux, garnissage plumes d'oie." },
    
    // Draps
    { id: 10, name: "Parure de lit coton bio", category: "draps", price: 32000, image: "https://images.unsplash.com/photo-1631049307264-da0ec9d70304?w=300&h=400&fit=crop", rating: 4.8, inStock: true, colors: ['#ffffff', '#74b9ff'], description: "Parure 100% coton biologique, ultra-douce." },
    { id: 11, name: "Drap housse satin", category: "draps", price: 18000, image: "https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=300&h=400&fit=crop", rating: 4.4, inStock: false, colors: ['#fd79a8', '#ffffff'], description: "Drap housse en satin premium, finition élégante." },
    { id: 12, name: "Couette premium 4 saisons", category: "draps", price: 55000, image: "https://images.unsplash.com/photo-1522771739844-6a9f6d5f14af?w=300&h=400&fit=crop", rating: 4.9, inStock: true, colors: ['#ffffff'], description: "Couette modulable 4 saisons, garnissage duvet." },
  ];

  const categories = [
    { id: "tous", name: "Tous", icon: "🛍️" },
    { id: "vetements-femme", name: "Femme", icon: "👗" },
    { id: "maillots-football", name: "Football", icon: "⚽" },
    { id: "decoration", name: "Déco", icon: "🏺" },
    { id: "draps", name: "Maison", icon: "🛏️" },
  ];

  // États
  const [selectedCategory, setSelectedCategory] = useState("tous");
  const [searchTerm, setSearchTerm] = useState("");
  const [showCart, setShowCart] = useState(false);
  const [showAuth, setShowAuth] = useState(false);
  const [showCheckout, setShowCheckout] = useState(false);
  const [showAdvancedSearch, setShowAdvancedSearch] = useState(false);
  const [selectedProduct, setSelectedProduct] = useState(null);
  const [advancedFilters, setAdvancedFilters] = useState({});
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  
  const { user, logout, cart, addToCart, wishlist, setWishlist } = useApp();

  // Filtrage des produits avec recherche avancée
  const filteredProducts = useMemo(() => {
    let filtered = products;
    
    if (selectedCategory !== "tous") {
      filtered = filtered.filter(product => product.category === selectedCategory);
    }
    
    if (searchTerm) {
      filtered = filtered.filter(product =>
        product.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
        product.description.toLowerCase().includes(searchTerm.toLowerCase())
      );
    }

    // Appliquer filtres avancés
    if (advancedFilters.minPrice) {
      filtered = filtered.filter(product => product.price >= parseInt(advancedFilters.minPrice));
    }
    if (advancedFilters.maxPrice) {
      filtered = filtered.filter(product => product.price <= parseInt(advancedFilters.maxPrice));
    }
    if (advancedFilters.rating) {
      filtered = filtered.filter(product => product.rating >= parseFloat(advancedFilters.rating));
    }
    if (advancedFilters.inStock) {
      filtered = filtered.filter(product => product.inStock);
    }
    
    return filtered;
  }, [selectedCategory, searchTerm, advancedFilters]);

  const toggleWishlist = (product) => {
    setWishlist(prev => {
      const exists = prev.find(item => item.id === product.id);
      if (exists) {
        return prev.filter(item => item.id !== product.id);
      }
      return [...prev, product];
    });
  };

  const isInWishlist = (productId) => {
    return wishlist.some(item => item.id === productId);
  };

  const cartTotal = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
  const cartItemsCount = cart.reduce((total, item) => total + item.quantity, 0);

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header amélioré */}
      <header className="bg-white shadow-sm sticky top-0 z-40 border-b">
        <div className="max-w-7xl mx-auto px-4">
          <div className="flex items-center justify-between h-16">
            <div className="flex items-center space-x-8">
              <h1 className="text-3xl font-bold bg-gradient-to-r from-purple-600 to-blue-600 bg-clip-text text-transparent">
                ELYSSTORE
              </h1>
              
              {/* Navigation desktop */}
              <nav className="hidden lg:flex space-x-6">
                {categories.map(category => (
                  <button
                    key={category.id}
                    onClick={() => setSelectedCategory(category.id)}
                    className={`px-4 py-2 rounded-full text-sm font-medium transition-all duration-300 hover:scale-105 ${
                      selectedCategory === category.id
                        ? 'bg-gradient-to-r from-purple-600 to-blue-600 text-white shadow-lg'
                        : 'text-gray-600 hover:text-gray-900 hover:bg-gray-100'
                    }`}
                  >
                    {category.icon} {category.name}
                  </button>
                ))}
              </nav>
            </div>

            <div className="flex items-center space-x-4">
              {/* Barre de recherche améliorée */}
              <div className="relative group">
                <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 w-4 h-4 group-focus-within:text-purple-600" />
                <input
                  type="text"
                  placeholder="Rechercher des produits..."
                  className="w-64 xl:w-80 pl-10 pr-12 py-3 bg-gray-100 rounded-full text-sm focus:outline-none focus:ring-2 focus:ring-purple-500 focus:bg-white transition-all"
                  value={searchTerm}
                  onChange={(e) => setSearchTerm(e.target.value)}
                />
                <button
                  onClick={() => setShowAdvancedSearch(true)}
                  className="absolute right-3 top-1/2 transform -translate-y-1/2 p-1 hover:bg-gray-200 rounded-full"
                  title="Recherche avancée"
                >
                  <Filter className="w-4 h-4 text-gray-400" />
                </button>
              </div>
              
              {/* Menu mobile */}
              <button 
                className="lg:hidden p-2 hover:bg-gray-100 rounded-full"
                onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
              >
                <Menu className="w-5 h-5" />
              </button>

              {/* Actions utilisateur */}
              <div className="hidden lg:flex items-center space-x-2">
                {user ? (
                  <div className="relative group">
                    <button className="flex items-center space-x-2 p-2 hover:bg-gray-100 rounded-full">
                      <img 
                        src={user.avatar} 
                        alt={user.name}
                        className="w-8 h-8 rounded-full"
                      />
                      <ChevronDown className="w-4 h-4" />
                    </button>
                    
                    {/* Menu déroulant utilisateur */}
                    <div className="absolute right-0 top-full mt-2 w-48 bg-white rounded-xl shadow-lg border py-2 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all">
                      <div className="px-4 py-2 border-b">
                        <p className="font-medium text-sm">{user.name}</p>
                        <p className="text-xs text-gray-500">{user.email}</p>
                      </div>
                      <button className="w-full px-4 py-2 text-left text-sm hover:bg-gray-100 flex items-center space-x-2">
                        <User className="w-4 h-4" />
                        <span>Mon profil</span>
                      </button>
                      <button className="w-full px-4 py-2 text-left text-sm hover:bg-gray-100 flex items-center space-x-2">
                        <Truck className="w-4 h-4" />
                        <span>Mes commandes</span>
                      </button>
                      <button 
                        onClick={logout}
                        className="w-full px-4 py-2 text-left text-sm hover:bg-gray-100 flex items-center space-x-2 text-red-600"
                      >
                        <LogOut className="w-4 h-4" />
                        <span>Se déconnecter</span>
                      </button>
                    </div>
                  </div>
                ) : (
                  <button 
                    onClick={() => setShowAuth(true)}
                    className="p-2 hover:bg-gray-100 rounded-full"
                  >
                    <LogIn className="w-5 h-5" />
                  </button>
                )}
                
                <button className="p-2 hover:bg-gray-100 rounded-full relative">
                  <Heart className="w-5 h-5" />
                  {wishlist.length > 0 && (
                    <span className="absolute -top-1 -right-1 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">
                      {wishlist.length}
                    </span>
                  )}
                </button>
                
                <button
                  onClick={() => setShowCart(!showCart)}
                  className="relative p-2 hover:bg-gray-100 rounded-full"
                >
                  <ShoppingBag className="w-5 h-5" />
                  {cartItemsCount > 0 && (
                    <span className="absolute -top-1 -right-1 bg-gradient-to-r from-purple-500 to-blue-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center animate-pulse">
                      {cartItemsCount}
                    </span>
                  )}
                </button>
              </div>
            </div>
          </div>
        </div>

        {/* Menu mobile */}
        {mobileMenuOpen && (
          <div className="lg:hidden bg-white border-t">
            <div className="px-4 py-4 space-y-2">
              {categories.map(category => (
                <button
                  key={category.id}
                  onClick={() => {
                    setSelectedCategory(category.id);
                    setMobileMenuOpen(false);
                  }}
                  className={`w-full text-left px-4 py-3 rounded-lg ${
                    selectedCategory === category.id
                      ? 'bg-purple-100 text-purple-600'
                      : 'hover:bg-gray-100'
                  }`}
                >
                  {category.icon} {category.name}
                </button>
              ))}
              
              <hr className="my-4" />
              
              {!user && (
                <button 
                  onClick={() => {
                    setShowAuth(true);
                    setMobileMenuOpen(false);
                  }}
                  className="w-full text-left px-4 py-3 rounded-lg hover:bg-gray-100 flex items-center space-x-2"
                >
                  <LogIn className="w-4 h-4" />
                  <span>Se connecter</span>
                </button>
              )}
            </div>
          </div>
        )}
      </header>

      {/* Bannière promotionnelle */}
      <div className="bg-gradient-to-r from-purple-600 to-blue-600 text-white py-3">
        <div className="max-w-7xl mx-auto px-4 text-center">
          <p className="text-sm font-medium">
            🎉 Livraison gratuite dès 50 000 F • Code: FREESHIP
          </p>
        </div>
      </div>

      {/* Contenu principal */}
      <div className="max-w-7xl mx-auto px-4 py-8">
        {/* En-tête section avec animations */}
        <div className="mb-8 text-center">
          <h2 className="text-4xl font-bold text-gray-900 mb-4 bg-gradient-to-r from-gray-900 to-gray-600 bg-clip-text text-transparent">
            {categories.find(cat => cat.id === selectedCategory)?.name || "Tous les produits"}
          </h2>
          <p className="text-gray-600 mb-6">
            Découvrez notre sélection de {filteredProducts.length} article(s) de qualité
          </p>
          
          {/* Filtres rapides */}
          <div className="flex justify-center space-x-4 mb-6">
            <button className="px-4 py-2 bg-white rounded-full shadow-sm border hover:shadow-md transition-all">
              Prix croissant
            </button>
            <button className="px-4 py-2 bg-white rounded-full shadow-sm border hover:shadow-md transition-all">
              Mieux notés
            </button>
            <button className="px-4 py-2 bg-white rounded-full shadow-sm border hover:shadow-md transition-all">
              Nouveautés
            </button>
          </div>
        </div>

        {/* Grille produits avec animations */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-8">
          {filteredProducts.map(product => (
            <div key={product.id} className="group cursor-pointer transform hover:scale-105 transition-all duration-300">
              <div className="relative bg-white rounded-3xl overflow-hidden shadow-md hover:shadow-xl transition-all duration-500">
                <div className="relative aspect-[3/4] overflow-hidden">
                  <img
                    src={product.image}
                    alt={product.name}
                    className="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"
                    onClick={() => setSelectedProduct(product)}
                  />
                  
                  {/* Badges */}
                  <div className="absolute top-4 left-4 space-y-2">
                    {!product.inStock && (
                      <span className="bg-red-500 text-white px-3 py-1 rounded-full text-xs font-medium">
                        Rupture
                      </span>
                    )}
                    {product.rating >= 4.5 && (
                      <span className="bg-green-500 text-white px-3 py-1 rounded-full text-xs font-medium">
                        Top vente
                      </span>
                    )}
                  </div>
                  
                  {/* Actions rapides */}
                  <div className="absolute top-4 right-4 space-y-2 opacity-0 group-hover:opacity-100 transition-all duration-300">
                    <button
                      onClick={() => toggleWishlist(product)}
                      className={`p-3 rounded-full backdrop-blur-sm transition-all duration-300 ${
                        isInWishlist(product.id)
                          ? 'bg-red-500 text-white scale-110'
                          : 'bg-white/90 text-gray-600 hover:bg-red-500 hover:text-white hover:scale-110'
                      }`}
                    >
                      <Heart className="w-4 h-4" fill={isInWishlist(product.id) ? "currentColor" : "none"} />
                    </button>
                    
                    <button
                      onClick={() => setSelectedProduct(product)}
                      className="p-3 rounded-full bg-white/90 text-gray-600 hover:bg-black hover:text-white transition-all duration-300"
                    >
                      <Eye className="w-4 h-4" />
                    </button>
                  </div>
                  
                  {!product.inStock && (
                    <div className="absolute inset-0 bg-black/60 flex items-center justify-center">
                      <span className="text-white font-semibold bg-black/70 px-6 py-3 rounded-full backdrop-blur-sm">
                        Rupture de stock
                      </span>
                    </div>
                  )}
                </div>
                
                <div className="p-6">
                  <div className="flex items-start justify-between mb-3">
                    <h3 className="font-semibold text-gray-900 text-lg line-clamp-2 flex-1">
                      {product.name}
                    </h3>
                    <div className="flex items-center ml-3 bg-yellow-50 px-2 py-1 rounded-full">
                      <Star className="w-3 h-3 text-yellow-400 fill-current" />
                      <span className="text-xs text-yellow-600 ml-1 font-medium">{product.rating}</span>
                    </div>
                  </div>
                  
                  <p className="text-gray-600 text-sm mb-4 line-clamp-2">
                    {product.description}
                  </p>
                  
                  {/* Couleurs disponibles */}
                  <div className="flex items-center space-x-2 mb-4">
                    <span className="text-xs text-gray-500">Couleurs:</span>
                    <div className="flex space-x-1">
                      {product.colors?.slice(0, 4).map((color, index) => (
                        <div
                          key={index}
                          className="w-4 h-4 rounded-full border-2 border-white shadow-sm ring-1 ring-gray-200"
                          style={{ backgroundColor: color }}
                        />
                      ))}
                      {product.colors?.length > 4 && (
                        <span className="text-xs text-gray-400 ml-1">+{product.colors.length - 4}</span>
                      )}
                    </div>
                  </div>
                  
                  <div className="flex items-center justify-between">
                    <div className="text-2xl font-bold text-gray-900">
                      {product.price.toLocaleString()}
                      <span className="text-sm font-normal text-gray-500 ml-1">F CFA</span>
                    </div>
                    <button
                      onClick={() => addToCart(product)}
                      disabled={!product.inStock}
                      className="bg-gradient-to-r from-purple-600 to-blue-600 hover:from-purple-700 hover:to-blue-700 disabled:from-gray-300 disabled:to-gray-400 text-white px-6 py-3 rounded-full text-sm font-semibold transition-all duration-300 disabled:cursor-not-allowed transform hover:scale-105 disabled:hover:scale-100 shadow-lg hover:shadow-xl"
                    >
                      {product.inStock ? 'Ajouter' : 'Indisponible'}
                    </button>
                  </div>
                </div>
              </div>
            </div>
          ))}
        </div>

        {filteredProducts.length === 0 && (
          <div className="text-center py-20">
            <div className="text-gray-300 text-8xl mb-6 animate-bounce">🔍</div>
            <h3 className="text-2xl font-semibold text-gray-600 mb-2">Aucun produit trouvé</h3>
            <p className="text-gray-500 mb-6">Essayez de modifier vos critères de recherche</p>
            <button
              onClick={() => {
                setSearchTerm("");
                setSelectedCategory("tous");
                setAdvancedFilters({});
              }}
              className="bg-gradient-to-r from-purple-600 to-blue-600 text-white px-6 py-3 rounded-full hover:shadow-lg transition-all"
            >
              Réinitialiser les filtres
            </button>
          </div>
        )}
      </div>

      {/* Panier moderne avec animations */}
      {showCart && (
        <div className="fixed inset-0 bg-black/60 z-50 backdrop-blur-sm animate-fadeIn" onClick={() => setShowCart(false)}>
          <div
            className="fixed right-0 top-0 h-full w-96 bg-white shadow-2xl transform transition-all duration-500 animate-slideInRight"
            onClick={(e) => e.stopPropagation()}
          >
            <div className="flex flex-col h-full">
              <div className="p-6 border-b bg-gradient-to-r from-purple-50 to-blue-50">
                <div className="flex items-center justify-between">
                  <div>
                    <h2 className="text-2xl font-bold">Mon Panier</h2>
                    <p className="text-sm text-gray-500">{cartItemsCount} article(s)</p>
                  </div>
                  <button
                    onClick={() => setShowCart(false)}
                    className="p-2 hover:bg-white rounded-full transition-colors"
                  >
                    <X className="w-6 h-6" />
                  </button>
                </div>
              </div>

              {cart.length === 0 ? (
                <div className="flex-1 flex items-center justify-center flex-col">
                  <div className="text-gray-300 text-8xl mb-6 animate-bounce">🛍️</div>
                  <h3 className="text-xl font-semibold text-gray-600 mb-2">Votre panier est vide</h3>
                  <p className="text-gray-500 text-center mb-6">Découvrez nos produits et ajoutez-les à votre panier</p>
                  <button
                    onClick={() => setShowCart(false)}
                    className="bg-gradient-to-r from-purple-600 to-blue-600 text-white px-6 py-3 rounded-full hover:shadow-lg transition-all"
                  >
                    Continuer mes achats
                  </button>
                </div>
              ) : (
                <>
                  <div className="flex-1 overflow-y-auto p-6 space-y-4">
                    {cart.map(item => (
                      <div key={item.id} className="flex space-x-4 bg-gray-50 p-4 rounded-2xl hover:bg-gray-100 transition-colors">
                        <img 
                          src={item.image} 
                          alt={item.name} 
                          className="w-20 h-24 object-cover rounded-xl shadow-sm" 
                        />
                        <div className="flex-1">
                          <h4 className="font-semibold text-gray-900 mb-1">{item.name}</h4>
                          <p className="text-purple-600 font-semibold">{item.price.toLocaleString()} F</p>
                          
                          <div className="flex items-center space-x-3 mt-3">
                            <button
                              onClick={() => {
                                const newQuantity = item.quantity - 1;
                                if (newQuantity === 0) {
                                  setCart(prev => prev.filter(cartItem => cartItem.id !== item.id));
                                } else {
                                  setCart(prev =>
                                    prev.map(cartItem =>
                                      cartItem.id === item.id
                                        ? { ...cartItem, quantity: newQuantity }
                                        : cartItem
                                    )
                                  );
                                }
                              }}
                              className="p-2 hover:bg-gray-200 rounded-full transition-colors"
                            >
                              <Minus className="w-4 h-4" />
                            </button>
                            <span className="w-8 text-center font-semibold">{item.quantity}</span>
                            <button
                              onClick={() => {
                                setCart(prev =>
                                  prev.map(cartItem =>
                                    cartItem.id === item.id
                                      ? { ...cartItem, quantity: cartItem.quantity + 1 }
                                      : cartItem
                                  )
                                );
                              }}
                              className="p-2 hover:bg-gray-200 rounded-full transition-colors"
                            >
                              <Plus className="w-4 h-4" />
                            </button>
                          </div>
                        </div>
                      </div>
                    ))}
                  </div>

                  <div className="p-6 border-t bg-gradient-to-r from-purple-50 to-blue-50">
                    <div className="space-y-3 mb-6">
                      <div className="flex justify-between text-sm">
                        <span>Sous-total:</span>
                        <span className="font-semibold">{cartTotal.toLocaleString()} F</span>
                      </div>
                      <div className="flex justify-between text-sm">
                        <span>Livraison:</span>
                        <span className="font-semibold">2 000 F</span>
                      </div>
                      <hr />
                      <div className="flex justify-between text-lg font-bold">
                        <span>Total:</span>
                        <span className="text-purple-600">{(cartTotal + 2000).toLocaleString()} F</span>
                      </div>
                    </div>
                    
                    <button 
                      onClick={() => {
                        setShowCart(false);
                        setShowCheckout(true);
                      }}
                      className="w-full bg-gradient-to-r from-purple-600 to-blue-600 hover:from-purple-700 hover:to-blue-700 text-white py-4 rounded-xl font-semibold transition-all transform hover:scale-105 shadow-lg hover:shadow-xl flex items-center justify-center space-x-2"
                    >
                      <CreditCard className="w-5 h-5" />
                      <span>Commander • {(cartTotal + 2000).toLocaleString()} F</span>
                    </button>
                    
                    <div className="flex items-center justify-center space-x-4 mt-4 text-xs text-gray-500">
                      <div className="flex items-center space-x-1">
                        <Shield className="w-3 h-3" />
                        <span>Paiement sécurisé</span>
                      </div>
                      <div className="flex items-center space-x-1">
                        <Truck className="w-3 h-3" />
                        <span>Livraison rapide</span>
                      </div>
                    </div>
                  </div>
                </>
              )}
            </div>
          </div>
        </div>
      )}

      {/* Modal produit améliorée */}
      {selectedProduct && (
        <div className="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 backdrop-blur-sm animate-fadeIn" onClick={() => setSelectedProduct(null)}>
          <div
            className="bg-white rounded-3xl max-w-4xl w-full max-h-[90vh] overflow-y-auto animate-scaleIn"
            onClick={(e) => e.stopPropagation()}
          >
            <div className="p-8">
              <div className="flex justify-between items-start mb-6">
                <div>
                  <h2 className="text-3xl font-bold text-gray-900 mb-2">{selectedProduct.name}</h2>
                  <div className="flex items-center space-x-4">
                    <div className="flex items-center bg-yellow-50 px-3 py-1 rounded-full">
                      <Star className="w-4 h-4 text-yellow-400 fill-current" />
                      <span className="ml-1 text-sm text-yellow-600 font-semibold">{selectedProduct.rating}</span>
                    </div>
                    <span className="text-3xl font-bold text-purple-600">
                      {selectedProduct.price.toLocaleString()} F
                    </span>
                  </div>
                </div>
                <button
                  onClick={() => setSelectedProduct(null)}
                  className="p-3 hover:bg-gray-100 rounded-full transition-colors"
                >
                  <X className="w-6 h-6" />
                </button>
              </div>
              
              <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div>
                  <img
                    src={selectedProduct.image}
                    alt={selectedProduct.name}
                    className="w-full h-96 object-cover rounded-2xl shadow-lg"
                  />
                </div>
                
                <div className="space-y-6">
                  <div>
                    <h3 className="font-semibold text-lg mb-2">Description</h3>
                    <p className="text-gray-600 leading-relaxed">{selectedProduct.description}</p>
                  </div>
                  
                  <div>
                    <h3 className="font-semibold text-lg mb-3">Couleurs disponibles</h3>
                    <div className="flex space-x-3">
                      {selectedProduct.colors?.map((color, index) => (
                        <button
                          key={index}
                          className="w-12 h-12 rounded-full border-4 border-white shadow-lg ring-2 ring-gray-200 hover:ring-purple-400 transition-all transform hover:scale-110"
                          style={{ backgroundColor: color }}
                        />
                      ))}
                    </div>
                  </div>
                  
                  <div className="flex items-center space-x-4 text-sm text-gray-600">
                    <div className="flex items-center space-x-1">
                      <Truck className="w-4 h-4" />
                      <span>Livraison 24-48h</span>
                    </div>
                    <div className="flex items-center space-x-1">
                      <Shield className="w-4 h-4" />
                      <span>Garantie 2 ans</span>
                    </div>
                  </div>
                  
                  <div className="flex space-x-4">
                    <button
                      onClick={() => toggleWishlist(selectedProduct)}
                      className={`flex-1 py-4 rounded-xl font-semibold transition-all ${
                        isInWishlist(selectedProduct.id)
                          ? 'bg-red-50 text-red-600 border-2 border-red-200'
                          : 'bg-gray-50 text-gray-600 border-2 border-gray-200 hover:bg-red-50 hover:text-red-600 hover:border-red-200'
                      }`}
                    >
                      <Heart className="w-5 h-5 inline mr-2" fill={isInWishlist(selectedProduct.id) ? "currentColor" : "none"} />
                      {isInWishlist(selectedProduct.id) ? 'Retiré des favoris' : 'Ajouter aux favoris'}
                    </button>
                    
                    <button
                      onClick={() => {
                        addToCart(selectedProduct);
                        setSelectedProduct(null);
                      }}
                      disabled={!selectedProduct.inStock}
                      className="flex-1 bg-gradient-to-r from-purple-600 to-blue-600 hover:from-purple-700 hover:to-blue-700 disabled:from-gray-300 disabled:to-gray-400 text-white py-4 rounded-xl font-semibold transition-all disabled:cursor-not-allowed transform hover:scale-105 disabled:hover:scale-100 shadow-lg hover:shadow-xl flex items-center justify-center space-x-2"
                    >
                      <ShoppingBag className="w-5 h-5" />
                      <span>{selectedProduct.inStock ? 'Ajouter au panier' : 'Rupture de stock'}</span>
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Modals */}
      <AuthModal isOpen={showAuth} onClose={() => setShowAuth(false)} />
      <AdvancedSearch 
        isOpen={showAdvancedSearch} 
        onClose={() => setShowAdvancedSearch(false)}
        onSearch={setAdvancedFilters}
      />
      <CheckoutModal isOpen={showCheckout} onClose={() => setShowCheckout(false)} />
      
      {/* Footer moderne */}
      <footer className="bg-gray-900 text-white mt-16">
        <div className="max-w-7xl mx-auto px-4 py-12">
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
            <div>
              <h3 className="text-2xl font-bold mb-4 bg-gradient-to-r from-purple-400 to-blue-400 bg-clip-text text-transparent">
                ELYSSTORE
              </h3>
              <p className="text-gray-400 mb-4">
                Votre boutique en ligne de confiance pour tous vos achats.
              </p>
              <div className="flex space-x-4">
                <div className="w-10 h-10 bg-purple-600 rounded-full flex items-center justify-center">
                  <span className="text-sm font-bold">f</span>
                </div>
                <div className="w-10 h-10 bg-blue-600 rounded-full flex items-center justify-center">
                  <span className="text-sm font-bold">t</span>
                </div>
                <div className="w-10 h-10 bg-pink-600 rounded-full flex items-center justify-center">
                  <span className="text-sm font-bold">i</span>
                </div>
              </div>
            </div>
            
            <div>
              <h4 className="font-semibold mb-4">Catégories</h4>
              <ul className="space-y-2 text-gray-400">
                <li><a href="#" className="hover:text-white transition-colors">Vêtements Femme</a></li>
                <li><a href="#" className="hover:text-white transition-colors">Maillots Football</a></li>
                <li><a href="#" className="hover:text-white transition-colors">Décoration</a></li>
                <li><a href="#" className="hover:text-white transition-colors">Maison</a></li>
              </ul>
            </div>
            
            <div>
              <h4 className="font-semibold mb-4">Service Client</h4>
              <ul className="space-y-2 text-gray-400">
                <li className="flex items-center space-x-2">
                  <Phone className="w-4 h-4" />
                  <span>+221 77 123 45 67</span>
                </li>
                <li className="flex items-center space-x-2">
                  <Mail className="w-4 h-4" />
                  <span>contact@elysstore.sn</span>
                </li>
                <li className="flex items-center space-x-2">
                  <MapPin className="w-4 h-4" />
                  <span>Dakar, Sénégal</span>
                </li>
              </ul>
            </div>
            
            <div>
              <h4 className="font-semibold mb-4">Informations</h4>
              <ul className="space-y-2 text-gray-400">
                <li><a href="#" className="hover:text-white transition-colors">À propos</a></li>
                <li><a href="#" className="hover:text-white transition-colors">Conditions de vente</a></li>
                <li><a href="#" className="hover:text-white transition-colors">Politique de confidentialité</a></li>
                <li><a href="#" className="hover:text-white transition-colors">Livraison & Retour</a></li>
              </ul>
            </div>
          </div>
          
          <div className="border-t border-gray-800 mt-8 pt-8 flex flex-col md:flex-row justify-between items-center">
            <p className="text-gray-400 text-sm">
              © 2024 ElysStore. Tous droits réservés.
            </p>
            <div className="flex items-center space-x-4 mt-4 md:mt-0">
              <div className="flex items-center space-x-2 text-sm text-gray-400">
                <Shield className="w-4 h-4" />
                <span>Paiements sécurisés</span>
              </div>
              <div className="flex items-center space-x-2 text-sm text-gray-400">
                <Truck className="w-4 h-4" />
                <span>Livraison rapide</span>
              </div>
            </div>
          </div>
        </div>
      </footer>

      {/* Centre de notifications */}
      <NotificationCenter />

      {/* Styles CSS pour les animations */}
      <style jsx>{`
        @keyframes fadeIn {
          from { opacity: 0; }
          to { opacity: 1; }
        }
        
        @keyframes slideInRight {
          from { transform: translateX(100%); }
          to { transform: translateX(0); }
        }
        
        @keyframes scaleIn {
          from { transform: scale(0.95); opacity: 0; }
          to { transform: scale(1); opacity: 1; }
        }
        
        @keyframes slide-in {
          from { transform: translateX(100%); opacity: 0; }
          to { transform: translateX(0); opacity: 1; }
        }
        
        .animate-fadeIn { animation: fadeIn 0.3s ease-out; }
        .animate-slideInRight { animation: slideInRight 0.5s ease-out; }
        .animate-scaleIn { animation: scaleIn 0.3s ease-out; }
        .animate-slide-in { animation: slide-in 0.5s ease-out; }
      `}</style>
    </div>
  );
};

// Application principale avec Provider
const App = () => {
  return (
    <AppProvider>
      <EcommerceApp />
    </AppProvider>
  );
};

export default App;
